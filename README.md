# scratch-ntfy-forwarder

Scratchの通知を、スマホの[ntfy](https://ntfy.sh)アプリに届けるツールです(非公式)。

## 0から始める使い方 (Windows)

### 1. Pythonを入れる
[python.org](https://www.python.org/downloads/) から Python 3.14 を入れます。

### 2. スマホにntfyを入れる
1. Google Play か App Store で「ntfy」を入れる
2. 通知を許可する
3. 「+」を押してトピック名を登録する(サーバーは ntfy.sh のまま)

トピック名は自分で決める合言葉です。半角の英数字で、他人に推測されない長い名前にします。

### 3. ダウンロードする
緑の「Code」→「Download ZIP」を押して、ZIPを右クリックし「すべて展開」します。

### 4. 起動して設定する
1. `start.bat` をダブルクリック
2. メモ帳が開いたら `username` にScratchのユーザー名、`ntfy_topic` に手順2のトピック名を書く(`"` は消さない)
3. 保存してメモ帳を閉じる
4. Scratchのパスワードを入力してEnter(文字は表示されません)

### 5. 確認する
`Scratchログイン成功` が出たら、そのまま画面を開いておきます。
別の人のフォローやコメントなど、新しい通知が来るとスマホに届きます。
初回起動より前の通知は送りません。PCがスリープすると止まります。

## 止め方
黒い画面で Ctrl+C。「バッチ ジョブを終了しますか」と出たら Y。

## うまくいかないとき
| 表示 | 対処 |
|---|---|
| `py` が認識されない | Pythonをインストールし直す |
| `ntfy_topic を設定してください` | `config.json` をメモ帳で開いて書き換える |
| `ログイン失敗` | ユーザー名とパスワードを確認する |
| スマホに届かない | アプリと `config.json` のトピック名が同じか確認する |

通知の送信だけ試す: `py -3.14 scratch_ntfy_forwarder_v2.py --test-ntfy`

## 注意
- `config.json` は公開しないでください(トピック名を知っている人は通知を読めます)
- 実際のScratch・ntfy.sh・Windowsでの動作は十分に検証していません

## License
MIT
