---
title: KMSキーの「削除予約」は取り消せる ― 取り消した直後の十数秒、状態と復号の結果がゆれた(AWS CLIで実測)
tags:
  - AWS
  - kms
  - awscli
  - Security
  - 暗号化
private: false
updated_at: '2026-11-30T16:52:59+09:00'
id: 3ae2001c158b84909d00
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

KMSのキーを、誤って削除予約してしまった場合、データは、もう復号できないのでしょうか。
結論は、待機期間の間なら、取り消せます。
この記事では、使い捨てのキーを作り、AWS CLIで、次の3点を、実測しました。

- 削除予約、取り消し、有効化の、各段階で、キーの状態が、どう変わるか
- 各段階で、暗号化したデータを、復号できるか
- 取り消した直後に、何が起きるか

実験は、コピーして動かせます。
使い捨てのキーを1つ作り、最後に、削除予約にして、片付けます。

## KMSキーの削除のしくみ

KMSのキーは、削除を予約すると、すぐには消えず、待機期間(7日から30日)の間、「PendingDeletion」の状態になります。
この間は、キーを使えません。ただし、予約は、取り消せます。
取り消した直後の状態は、「Enabled」ではなく、「Disabled」です。もう一度、有効化して、はじめて、使えるようになります。

この記事では、この流れを、実際に動かして確かめます。

## 実験: 状態と復号の可否を、記録する

東京リージョン(ap-northeast-1)で、次のスクリプトを、動かします。
Bashで動きます(WindowsのGit Bashでも、動きました)。
暗号文は、同じフォルダの `ct.bin` に、一時的に、置きます。

```bash
# kms-lab.sh
#!/bin/bash
# KMSキーの「削除予約」を取り消す実験。使い捨てキーを1つ作り、状態と、復号の可否を記録する。
export AWS_PAGER=""
R=ap-northeast-1
ts()    { date -u +"%H:%M:%S"; }
state() { aws kms describe-key --key-id "$KEY" --region $R --query 'KeyMetadata.KeyState' --output text; }
dec() {
  if aws kms decrypt --ciphertext-blob fileb://ct.bin --key-id "$KEY" --region $R \
       --query Plaintext --output text >/dev/null 2>err.txt; then echo "成功"
  else echo "失敗($(grep -o '[A-Za-z]*Exception' err.txt | head -1))"; fi
}

echo "[$(ts)] 1. キーを作る"
KEY=$(aws kms create-key --description "qiita-lab" --region $R \
  --tags TagKey=purpose,TagValue=qiita-lab --query KeyMetadata.KeyId --output text)
echo "  state=$(state)"

echo "[$(ts)] 2. 暗号化する"
aws kms encrypt --key-id "$KEY" --region $R --plaintext "$(printf 'delivery-slip-0001' | base64)" \
  --query CiphertextBlob --output text | tr -d '\r\n' | base64 -d > ct.bin
echo "  state=$(state)  decrypt=$(dec)"

echo "[$(ts)] 3. 削除を予約する(待機7日)"
aws kms schedule-key-deletion --key-id "$KEY" --pending-window-in-days 7 --region $R >/dev/null
echo "  state=$(state)  decrypt=$(dec)"

echo "[$(ts)] 4. 削除の予約を取り消す → 2秒おきに、状態と復号を記録"
aws kms cancel-key-deletion --key-id "$KEY" --region $R >/dev/null
for i in $(seq 1 12); do echo "  [$(ts)] state=$(state)  decrypt=$(dec)"; sleep 2; done

echo "[$(ts)] 5. キーを有効化する"
aws kms enable-key --key-id "$KEY" --region $R
echo "  state=$(state)  decrypt=$(dec)"

echo "[$(ts)] 6. 後片付け: 再び削除を予約する(待機7日)"
aws kms schedule-key-deletion --key-id "$KEY" --pending-window-in-days 7 --region $R >/dev/null
echo "  state=$(state)"
rm -f ct.bin err.txt
```

流れは、次のとおりです。
各段階の、復号の結果も、図に、載せています。

```mermaid
flowchart LR
  A["Enabled<br/>復号: 成功"] -->|schedule-key-deletion| B["PendingDeletion<br/>復号: 失敗<br/>KMSInvalidStateException"]
  B -->|cancel-key-deletion| C["Disabled<br/>復号: 失敗<br/>DisabledException"]
  C -->|enable-key| A
```

## 結果

AWSのコンソール(KMS)で、各段階の画面を、撮りました。
同じ手順を、もう1つ、別のキーで行い、状態を進めるたびに、画面を開いて、撮っています。

**キーを作った直後(ステータス: 有効)**

![有効](https://raw.githubusercontent.com/geeknow112/qiita-devex12/main/images/kms-deletion/console-1-enabled.png)

**削除を予約した後(ステータス: 削除保留中、スケジュールされた削除日が、7日後)**

![削除保留中](https://raw.githubusercontent.com/geeknow112/qiita-devex12/main/images/kms-deletion/console-2-pending-deletion.png)

**予約を取り消した後(ステータス: 無効)**

![無効](https://raw.githubusercontent.com/geeknow112/qiita-devex12/main/images/kms-deletion/console-3-disabled.png)

スクリプトの出力は、次のとおりです(3回目)。

```text
[07:28:00] 1. キーを作る
  state=Enabled
[07:28:01] 2. 暗号化する
  state=Enabled  decrypt=成功
[07:28:04] 3. 削除を予約する(待機7日)
  state=PendingDeletion  decrypt=失敗(KMSInvalidStateException)
[07:28:06] 4. 削除の予約を取り消す → 2秒おきに、状態と復号を記録
  [07:28:07] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:10] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:14] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:17] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:21] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:25] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:28] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:32] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:36] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:39] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:43] state=Disabled  decrypt=失敗(DisabledException)
  [07:28:47] state=PendingDeletion  decrypt=失敗(DisabledException)
[07:28:51] 5. キーを有効化する
  state=Enabled  decrypt=成功
[07:28:53] 6. 後片付け: 再び削除を予約する(待機7日)
  state=PendingDeletion
```

| 段階 | キーの状態 | 復号 |
|---|---|---|
| キーを作った直後 | Enabled | 成功 |
| 削除を予約した後 | PendingDeletion | 失敗(`KMSInvalidStateException`) |
| 予約を取り消した後 | Disabled | 失敗(`DisabledException`) |
| 有効化した後 | Enabled | 成功 |

説明どおり、取り消しただけでは、復号できません。
有効化まで行って、はじめて、元のデータを復号できました。

## 取り消した直後に、結果がゆれた

実験は、全部で3回、行いました。
2回目は、取り消したあとの記録だけを行う、別のスクリプト(`kms-retest.sh`。全文は、下に載せています)で、既存の実験用キーに対して、行いました。
2回目と3回目は、取り消したあとを、繰り返し記録しています(`sleep 2` を挟み、API呼び出しの時間を含めて、約3〜4秒おきです)。
1回目は、取り消した直後に、1回だけ、復号を試しています。
上の結果は、3回目のものです。

取り消した直後の、結果は、次のとおりでした。

| 実行 | 取り消し直後の記録 |
|---|---|
| 1回目 | 状態は Disabled で、**復号が、成功した** |
| 2回目 | 15回の確認のうち、最初の3回は、Disabledで失敗。続く2回は、状態が **Enabled** と表示された。その次の1回は、状態が Disabled で、**復号が成功した**。それ以降は、安定して、Disabledで失敗した |
| 3回目 | 12回の確認のうち、11回は、Disabledで失敗。最後の1回は、状態が **PendingDeletion** と表示された(復号は失敗) |

2回目の出力は、次のとおりです。

```text
準備: 取り消し→有効化→暗号化→削除予約
PendingDeletion
[07:20:30] 取り消す
[07:20:31] state=Disabled  decrypt=失敗(DisabledException)
[07:20:34] state=Disabled  decrypt=失敗(DisabledException)
[07:20:38] state=Disabled  decrypt=失敗(DisabledException)
[07:20:41] state=Enabled  decrypt=失敗(DisabledException)
[07:20:45] state=Enabled  decrypt=失敗(KMSInvalidStateException)
[07:20:49] state=Disabled  decrypt=成功
[07:20:52] state=Disabled  decrypt=失敗(DisabledException)
[07:20:56] state=Disabled  decrypt=失敗(DisabledException)
[07:20:59] state=Disabled  decrypt=失敗(DisabledException)
[07:21:03] state=Disabled  decrypt=失敗(DisabledException)
[07:21:07] state=Disabled  decrypt=失敗(DisabledException)
[07:21:10] state=Disabled  decrypt=失敗(DisabledException)
[07:21:14] state=Disabled  decrypt=失敗(DisabledException)
[07:21:17] state=Disabled  decrypt=失敗(DisabledException)
[07:21:21] state=Disabled  decrypt=失敗(DisabledException)
後片付け
PendingDeletion	2026-12-07T16:21:25.483000+09:00
```

<details><summary>kms-retest.sh の全文</summary>

`KEY` は、実験用に作ったキーのIDです。自分のキーのIDに、置き換えてください。
`cygpath` は、WindowsのGit Bash向けです。LinuxやmacOSでは、`CT=ct2.bin` に、書き換えてください。

```bash
# kms-retest.sh
#!/bin/bash
# 再検証: 削除予約の取り消し直後(状態=Disabled)に、復号が成功するかを、2秒おきに、30秒間、記録する。
export AWS_PAGER="" MSYS_NO_PATHCONV=1
R=ap-northeast-1
KEY=3794fa8f-c45f-4b75-a5ed-af27e084dd6c
ts() { date -u +"%H:%M:%S"; }
CT="$(cygpath -m "$(dirname "$(readlink -f "$0")")")/ct2.bin"
state() { aws kms describe-key --key-id "$KEY" --region $R --query 'KeyMetadata.KeyState' --output text; }
dec() { if aws kms decrypt --ciphertext-blob "fileb://$CT" --key-id "$KEY" --region $R --query Plaintext --output text >/dev/null 2>/tmp/err.txt; then echo "成功"; else echo "失敗($(grep -o '[A-Za-z]*Exception' /tmp/err.txt | head -1))"; fi; }
echo "準備: 取り消し→有効化→暗号化→削除予約"
aws kms cancel-key-deletion --key-id "$KEY" --region $R --query KeyId --output text >/dev/null
aws kms enable-key --key-id "$KEY" --region $R
aws kms encrypt --key-id "$KEY" --region $R --plaintext "$(printf 'delivery-slip-0002' | base64)" --query CiphertextBlob --output text | tr -d '\r\n' | base64 -d > "$CT" 2>/dev/null
aws kms schedule-key-deletion --key-id "$KEY" --pending-window-in-days 7 --region $R --query KeyState --output text
echo "[$(ts)] 取り消す"
aws kms cancel-key-deletion --key-id "$KEY" --region $R --query KeyId --output text >/dev/null
for i in $(seq 1 15); do echo "[$(ts)] state=$(state)  decrypt=$(dec)"; sleep 2; done
echo "後片付け"
aws kms schedule-key-deletion --key-id "$KEY" --pending-window-in-days 7 --region $R --query '[KeyState,DeletionDate]' --output text 2>&1 | tail -1
rm -f "$CT"
```

</details>

「Disabled」と表示されているのに、復号が、成功する場合がありました。
また、取り消したあとなのに、前の状態(Enabled、PendingDeletion)が、一瞬、表示される場合もありました。
2回目は、取り消しから、約20秒で、安定しました。
3回目は、取り消しから、約40秒後の、最後の確認でも、古い状態(PendingDeletion)が、見えました。

原因は、確認していません。
私は、状態の変更が、すべての場所に、反映されるまでに、少し時間がかかるため、古い状態を、見ることがあるのだと考えています(推測です)。

## 運用で気をつけること

実験から、次の3点が言えます。

1. 取り消した直後の、1回の確認を、信じない。状態が、安定して「Disabled」になるまで、1分ほど、待って、確認する(今回の実験では、最長で、約40秒後にも、古い状態が見えました)。
2. 有効化したあとは、実際に、復号して、確かめる。状態の表示だけで、判断しない。
3. 取り消せるのは、待機期間の間だけ。誤りに気づいたら、すぐに、取り消す。

## 後片付け

実験用のキーは、スクリプトの最後で、削除予約にしています(7日後に、削除されます)。
既存のキーには、触れていません。

## まとめ

> 削除予約は、待機期間の間なら、取り消せる。取り消した直後は「Disabled」で、有効化して、はじめて、復号できる。

反映には、数十秒の、ゆれがあります。
取り消したあとは、状態が安定するのを待ち、有効化したあとは、実際に、復号して、確かめます。
