# UmaGame · 星蹄短途盃

以手機直向操作為主的 800 公尺草地賽馬遊戲。從斜後方跟拍白馬サイハルセ，與三匹對手在右迴草地上競逐。全身 Q 版模型沿用原畫的額星、淡藍馬具與紅色尾結。

## 遊玩

用手機開啟[線上版「星蹄短途盃」](https://lfxxxpsn.github.io/umagame/)，點選「開始比賽」。也可以下載 [index.html](./index.html) 後用瀏覽器開啟。程式、角色圖和賽道背景都內嵌在這一個檔案中，可離線遊玩。

- 手機上用左手拇指點方向鍵換線，右手拇指可同時按住衝刺。單手玩時，也可以按住衝刺鍵並左右滑動換線。放開就回氣。
- 換線途中再點一次方向，馬匹抵達後會嘗試下一次換線。旁邊有馬時須先拉開距離。桌面版使用 A、D 換線。
- 倒數時可先按住衝刺鍵或空白鍵，起跑即加速。放開回復體力。前 600 公尺內，放開衝刺並跟在同線前馬後方 2 至 18 公尺，可累積「末腳」。
- 最後 200 公尺按住衝刺會自動消耗末腳，提高速度。移到空線可避免被前馬擋下。
- 左右拖曳賽道或按住左右方向鍵可繞著白馬觀看，鬆開回到斜後方。右上角的路線圖顯示白馬所在的位置。過右彎時，靠內欄的路程較短。
- 體力耗盡後，放開回復至 36% 即可再次衝刺。
- 可隨時暫停。所有賽駒過線後會顯示成績，個人最佳時間儲存在瀏覽器中。

賽道使用原生 WebGL 繪製。瀏覽器無法取得 WebGL 時，會以 Canvas 投影相同的 3D 模型。開啟系統的「減少動態效果」可讓馬匹維持固定姿勢。

本作的原創賽道一圈 1,600 公尺。800 公尺賽從對面直線起跑，經過第三、第四彎道，進入看台前的 262 公尺終點直線。右迴配置和終點直線長度取材自函館競馬場，持續追蹤主角馬的鏡頭參考《Winning Post 10》的賽事演出。[JRA 函館競馬場](https://jra.jp/facilities/race/hakodate/course/) · [《Winning Post 10》賽事畫面](https://www.gamecity.ne.jp/winningpost10/system-race.html)

選位影響能量的構想參考《Pocket Card Jockey》，途中配速影響最後衝刺的構想參考《Champion Jockey》。星蹄短途盃以同線跟跑距離和末段移線實現這些取捨。[任天堂玩法手冊](https://csassets.nintendo.com/noaext/image/private/t_KA_PDF/manual-3DS-pocket-card-jockey-en#page=45) · [《Champion Jockey》製作人訪談](https://game.watch.impress.co.jp/docs/news/454084.html)

## GitHub Pages

GitHub Pages 使用 **Deploy from a branch**，從 `main` 分支的根目錄發布。將新版 `index.html` 推送至 `main` 後，GitHub 會自動部署。
