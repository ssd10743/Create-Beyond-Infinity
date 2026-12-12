# Create: Beyond Infinity
![alt text](Create_Beyond_Infinity.png)

## 記憶體設置
最小記憶體用量推薦設置為1024MB

最大記憶體用量推薦設置為8192MB

## JVM設置
推薦按照以下JVM設定進行啟動
```powershell
-XX:+UseZGC -XX:+ZGenerational -XX:+PerfDisableSharedMem
```
## 已知問題
1.AeroEngine 的大型發動機風扇無法正常渲染，目前確定是 IRIS 所導致(除非 IRIS 或該模組更新修復，不然應該永遠會有這個問題。 ~~IRIS 應該不會再有新版本了~~)

2.在高頻率的創建世界時，會遇到 Voxy World Gen 與 C2ME 產生衝突而引發遊戲崩潰

3.安裝 ScalableLux 在遊玩伺服器時，使用 Create 的板手將"物理化"的方塊拆除會導致遊戲閃退

## 預計支援
1.Radiance 光線追蹤模組(暫時擱置，太多衝突了。~~或許永遠無法適配~~)


所有模組皆來自於 Modrinth、CurseForge 與 Github