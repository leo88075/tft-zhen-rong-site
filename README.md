# TFT 陣容 — Set 19（Prismatic Tour）

OP.GG Patch 19.2、全球白金以上、最近 72 小時快照（2026-12-17），36 套陣容、
94 位角色裝備排行、轉職徽章需求。資料與 Muse 上的 TFT 陣容網站相同版本。

## 開啟網站

本目錄只有 `index.html` 一個檔案，圖片全部使用公開網址，不需要本地
`assets/` 資料夾。上傳到 GitHub 後開啟 GitHub Pages 即可：

1. Repo → Settings → Pages
2. Source 選「Deploy from a branch」
3. Branch 選 `main`，資料夾選 `/ (root)`，儲存
4. 網址會是 `https://leo88075.github.io/tft-zhen-rong-site/`

## 圖片來源

- 角色頭像（一般角色）：Riot Data Dragon 16.24.1
  `https://ddragon.leagueoflegends.com/cdn/16.24.1/img/champion/<Name>.png`
- 角色頭像（Baron Nashor、Tibbers、Kobuko、Alune）：Community Dragon
  `https://raw.communitydragon.org/latest/game/assets/characters/...`
- 角色頭像（Smeech）：tft.ninja Set 19
  `https://tft.ninja/img/sets/19/champions/smeech.webp`
- 裝備（一般）：Riot Data Dragon 16.24.1
  `https://ddragon.leagueoflegends.com/cdn/16.24.1/img/item/<id>.png`
- 裝備（TFT 專屬）：Community Dragon TFT 物品圖
  `https://raw.communitydragon.org/latest/game/assets/maps/...`
- 裝備（6 個轉職徽章、古風雙卷軸）：tft.tools Set 19
  `https://ap.tft.tools/img/items_s14/<file>.jpg?w=36`
- 徽章／特性圖：tft.ninja Set 19（SVG）
  `https://tft.ninja/img/sets/19/traits/<slug>.svg`

以上 167 個圖片網址在 2026-12-17 都已用 curl 驗證回 HTTP 200 且為圖片。
角色、裝備、徽章的對照表寫在 `index.html` 開頭的 `CHAMP_IMG`、`STEM_IMG`、
`ITEM_IMG`、`TRAIT_IMG`。版權屬 Riot Games；本站僅供個人參考使用。
