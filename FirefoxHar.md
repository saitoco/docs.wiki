# Firefox で Har ファイルを保存する手順

以下も参照。

 * https://confluence.atlassian.com/kb/generating-har-files-and-analysing-web-requests-720420612.html#GeneratingHARfilesandAnalysingWebRequests-HowtogenerateaHARFile

## 1. Firefox の開発ツールを開く

Firefox を起動し、`ツール > ウェブ開発 > 開発ツール` で開発ツールを開きます。

## 2. キャッシュを無効化する

右側の歯車アイコンをクリックして設定画面を表示、「HTTPキャッシュを無効化 (ツールボックスを開いているとき)」にチェックを入れます。
開発ツールを開いている最中は、キャッシュが無効になります。

![image](https://user-images.githubusercontent.com/11028/28443534-984b9f48-6df1-11e7-85d2-1fe5de59faa8.png)

## 3. ネットワークをクリックする

開発ツールの `ネットワーク` をクリックします。
![image](https://user-images.githubusercontent.com/11028/28443601-19ebc5f0-6df2-11e7-939e-9999b9dd169f.png)

## 4. 計測対象のページを開く

URL欄に入力、あるいはブックマークを選ぶなどして、計測対象のページを開きます。
完全に読み込まれたら、もう一度再読み込み (リロード) します。URL の横にある、丸くなった矢印のボタンを押します。 ![image](https://user-images.githubusercontent.com/11028/28443805-7aee02a4-6df3-11e7-9070-3bd3c81bede3.png)

## 5. 正しいページを見ていて、キャッシュを見ていないことを確認する

`ネットワーク` の左側の数字の大半が `200` になっていることを確認します。`301`, `302` などが含まれている場合もあります。

![image](https://user-images.githubusercontent.com/11028/28443861-e51a2fae-6df3-11e7-9002-a213a46fea7b.png)

`ネットワーク` の一番上の行に、計測対象のページのパス部分 (`https://www.example.com/foo/bar/` だったら `/foo/bar/`) が表示されていることを確認します。

## 6. har ファイルで保存

`ネットワーク` に表示されている一覧のどこかを右クリックし、`Har 形式で全て保存` を選びます。
