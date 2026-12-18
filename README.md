<div align="center">
  <img src="./assets/noa-midnight-cover.png" width="100%" alt="Noa Midnight，Sunbird 的深色藍紫主題。右側展示 Spectral 英文、霞鶩文楷 TC 繁體中文與主題配色。">
  <p>給 Discord Phoenix 的 Sunbird 主題。淡紫選取、冰藍連結，搭配透出桌布的深色聊天面板。</p>
  <p>
    <a href="https://github.com/baihufox3210/noa-midnight-sunbird/archive/refs/heads/main.zip"><strong>下載 ZIP</strong></a>
    · <a href="#安裝">安裝</a>
    · <a href="#字型試讀">字型試讀</a>
    · <a href="#更換桌布">更換桌布</a>
  </p>
</div>

## 安裝

1. 下載並解壓縮 ZIP。
2. 在 Discord 的 **使用者設定 → Sunbird → Themes** 開啟主題資料夾。若看不到 Themes，請先在 Plugins 啟用 `desktop-themes`。
3. 把 `noa-midnight.theme.css`、`wallpaper.jpg` 和整個 `fonts/` 放進主題資料夾，再選用 **Noa Midnight**。
4. 要顯示桌布，請安裝並啟用 [shader-background](https://github.com/sunbird-tools/plugins)。依 Sunbird 的提示完成授權後重新啟動 Discord。

## 字型試讀

英文使用 **Spectral**，繁體中文使用 **霞鶩文楷 TC**。想試一段常用的聊天文字，可以從 ZIP 開啟 `zh-font-preview.html`，在瀏覽器輸入文字並切換字級。試讀頁透過 Google Fonts 載入字型。

## 更換桌布

公開版附上藍紫漸層桌布。把自己的 JPEG 或 PNG 放進主題資料夾，將主題檔開頭的 `@image "wallpaper.jpg"` 改為自備圖片的檔名。主題會裁切圖片以填滿視窗，並加上深藍紫遮罩。

## 字型來源與相容性

`Noa Spectral WenKai` 合併了 [Spectral](https://github.com/productiontype/Spectral) 的西文字形與 [霞鶩文楷 TC](https://github.com/lxgw/LxgwWenKaiTC) 的中文字形。兩套字型的 SIL Open Font License 收錄在 [fonts/](fonts/)。程式碼字型使用系統已安裝的 JetBrains Mono。

主題曾在 Linux x86-64 的 Sunbird 上使用。桌布需要外掛支援該平台的繪圖環境。
