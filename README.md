# Noa Midnight for Sunbird

給 Discord Phoenix 的深色藍紫主題。英文用 Spectral，繁體中文用霞鶩文楷 TC。主題附上藍紫漸層桌布，以及可輸入文字和切換字級的 [繁中字型比較頁](zh-font-preview.html)。

## 安裝

1. 從 GitHub 的 **Code → Download ZIP** 下載並解壓縮。
2. 在 Discord 的 **使用者設定 → Sunbird → Themes** 開啟主題資料夾。若看不到 Themes，請先在 Plugins 啟用 `desktop-themes`。
3. 把 `noa-midnight.theme.css`、`wallpaper.jpg` 和整個 `fonts/` 放到主題資料夾，再選用 **Noa Midnight**。
4. 如要顯示圖片，請從 Sunbird 安裝並啟用 [shader-background](https://github.com/sunbird-tools/plugins) 外掛。依 Sunbird 的提示完成授權後重新啟動 Discord，讓背景外掛隨視窗載入。

## 更換桌布

把自己的 JPEG 或 PNG 放在主題資料夾，將主題檔第一段的 `@image "wallpaper.jpg"` 改成該檔名。主題會裁切圖片以填滿視窗，並加上深藍紫遮罩。

## 字型來源

`Noa Spectral WenKai` 合併了 [Spectral](https://github.com/productiontype/Spectral) 的西文字形與 [霞鶩文楷 TC](https://github.com/lxgw/LxgwWenKaiTC) 的中文字形。兩套字型的 SIL Open Font License 都收錄在 `fonts/`。程式碼字型設定使用系統已安裝的 JetBrains Mono。

## 相容性

本主題曾在 Linux x86-64 的 Sunbird 上使用。圖片背景需要外掛支援該平台的繪圖環境。
