# Chrome で Har ファイルを保存する手順

以下も参考。 See also:

 * https://confluence.atlassian.com/kb/generating-har-files-and-analysing-web-requests-720420612.html#GeneratingHARfilesandAnalysingWebRequests-HowtogenerateaHARFile

## 1. Chrome の Developer Tools を開きます

以下を参考に Chrome の Developer Tools を開いてください。

Open Chrome Developer Tools.

 * https://developer.chrome.com/devtools

## 2. Network タブを開く

Network タブを開き、

Open Network Tab,

![image](https://cloud.githubusercontent.com/assets/11028/25125233/02d3b04e-2469-11e7-939a-7dc36fb99e6e.png)

 * Check "Disable Cache"
 * Select "No throtting"
 * Select "All"

してください。

## 3. 計測したいサイトにアクセス

Access the target URL.

## 4. 赤い数字が表示されたのを確認

Confirm red number.

![image](https://cloud.githubusercontent.com/assets/11028/25125399/aa02ea88-2469-11e7-930d-02ba404d3113.png)

## 5. 右クリックで Save as Har with Content を選択、ファイルを保存

Right click and "Save as Har with Content".

![image](https://cloud.githubusercontent.com/assets/11028/25125463/e2e19430-2469-11e7-9b62-db1fcafb3832.png)

## 6. 何度かリロードして 2, 3, 4 を繰り返し

いくつか Har ファイルを保存して、それらのファイルをお送りください。

時間帯を変えるなどして、遅いときのデータ、速いときのデータがあるとベストです。

Send us some Har files.
It will be fine, if you can take AM/PM, fast/slow data.

