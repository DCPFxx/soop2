---
version: alpha
name: K-Stream
description: SOOP 主播列表的韓系直播平台設計系統。치지직式深色緊湊骨架（深灰面階層、SOOP 藍啟用狀態、16:9 縮圖 feed）主強調改 SOOP 藍；資訊優先、Flat 無陰影裝飾，像原生直播平台而不是形象網站。
colors:
  primary: "#0182FF"
  bg: "#141517"
  bg-deep: "#0E0F10"
  bg-top: "#181D24"
  surface: "#1B1C1E"
  surface-2: "#202224"
  surface-3: "#2E3033"
  line: "#2E3033"
  line-strong: "#3A3D40"
  ink: "#F2F3F5"
  muted: "#9BA0A8"
  faint: "#7D838D"
  accent: "#0182FF"
  accent-bright: "#2E9BFF"
  accent-ink: "#FFFFFF"
  accent-soft: "#5CAEFF"
  accent-strong: "#0B74D6"
  accent-strong-hover: "#0A68C2"
  live: "#E91916"
  soop: "#0182FF"
  soop-soft: "#5CAEFF"
  twitch: "#B794FF"
  twitch-badge: "#6441A5"
  panda: "#FF8FBF"
  panda-badge: "#D6336C"
  success: "#2FBF71"
  warning: "#FFC078"
  danger: "#FF8585"
  danger-strong: "#B4232E"
  pixel-frame: "#8FEFF5"
  pixel-border: "#2B2BD6"
  pixel-violet: "#4B2FE0"
  pixel-titlebar: "#F5C6F7"
  pixel-title-ink: "#3B2BD6"
  pixel-paper: "#FFFBFF"
  pixel-ink: "#2A2356"
  pixel-muted: "#6B6390"
  pixel-soft: "#F3E8FF"
  pixel-line: "#C9B8F5"
  pixel-nav-bg: "rgba(255, 251, 255, .55)"
  pixel-nav-bg-hover: "rgba(245, 198, 247, .88)"
typography:
  display:
    fontFamily: Pretendard Variable
    fontSize: 1.125rem
    fontWeight: 800
    lineHeight: 1.25
  heading:
    fontFamily: Pretendard Variable
    fontSize: 1.25rem
    fontWeight: 700
    lineHeight: 1.3
  card-title:
    fontFamily: Pretendard Variable
    fontSize: 0.9375rem
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: Pretendard Variable
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  body-sm:
    fontFamily: Pretendard Variable
    fontSize: 0.8125rem
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Pretendard Variable
    fontSize: 0.8125rem
    fontWeight: 600
    lineHeight: 1.4
  caption:
    fontFamily: Pretendard Variable
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.5
  badge:
    fontFamily: Pretendard Variable
    fontSize: 0.6875rem
    fontWeight: 800
    lineHeight: 1.3
    letterSpacing: 0.04em
  body-fallback:
    fontFamily: Noto Sans TC
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.5
  pixel-title:
    fontFamily: Press Start 2P
    fontSize: 0.9375rem
    fontWeight: 700
    lineHeight: 1.5
  icon:
    fontFamily: Material Symbols Outlined
    fontSize: 1.25rem
    fontWeight: 400
    lineHeight: 1
rounded:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 12px
  full: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
components:
  button-primary:
    backgroundColor: "{colors.accent-strong}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 16px
  button-primary-hover:
    backgroundColor: "{colors.accent-strong-hover}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 16px
  button-live:
    backgroundColor: "{colors.live}"
    textColor: "#FFFFFF"
    typography: "{typography.heading}"
    height: 60px
    padding: 18px
  button-live-hover:
    backgroundColor: "{colors.danger-strong}"
    textColor: "#FFFFFF"
    typography: "{typography.heading}"
    height: 60px
    padding: 18px
  button-channel:
    backgroundColor: "{colors.pixel-soft}"
    textColor: "{colors.pixel-ink}"
    typography: "{typography.body}"
    height: 60px
    padding: 18px
  button-channel-hover:
    backgroundColor: "{colors.pixel-titlebar}"
    textColor: "{colors.pixel-ink}"
    typography: "{typography.body}"
    height: 60px
    padding: 18px
  button-ghost:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 16px
  button-ghost-hover:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 16px
  filter-chip:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    height: 34px
    padding: 14px
  filter-chip-active:
    backgroundColor: "{colors.accent-strong}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    height: 34px
    padding: 14px
  search-pill:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.full}"
    height: 42px
    padding: 16px
  input-field:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 14px
  streamer-thumb:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 20px
  brand-mark:
    backgroundColor: "{colors.soop}"
    textColor: "#FFFFFF"
    typography: "{typography.heading}"
    rounded: "{rounded.md}"
    height: 34px
    padding: 8px
  live-pill:
    backgroundColor: "{colors.live}"
    textColor: "#FFFFFF"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  viewer-overlay:
    backgroundColor: "{colors.bg-deep}"
    textColor: "#FFFFFF"
    typography: "{typography.caption}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-soop:
    backgroundColor: "{colors.soop}"
    textColor: "#FFFFFF"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-twitch:
    backgroundColor: "{colors.twitch-badge}"
    textColor: "#FFFFFF"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-panda:
    backgroundColor: "{colors.panda-badge}"
    textColor: "#FFFFFF"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-soop-gallery:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.soop-soft}"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-twitch-gallery:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.twitch}"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  badge-panda-gallery:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.panda}"
    typography: "{typography.badge}"
    rounded: "{rounded.xs}"
    padding: 7px
  tab-active:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.accent}"
    typography: "{typography.label}"
    height: 44px
    padding: 16px
  stat-pill:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.sm}"
    height: 30px
    padding: 10px
  divider:
    backgroundColor: "{colors.line}"
    height: 1px
  divider-strong:
    backgroundColor: "{colors.line-strong}"
    height: 1px
  text-caption:
    textColor: "{colors.faint}"
    typography: "{typography.caption}"
  link:
    textColor: "{colors.accent-soft}"
    typography: "{typography.body-sm}"
  status-joined:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.success}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px
  status-pending:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.warning}"
    typography: "{typography.label}"
    rounded: "{rounded.xs}"
    padding: 10px
  text-danger:
    textColor: "{colors.danger}"
    typography: "{typography.body-sm}"
  pixel-window:
    backgroundColor: "{colors.pixel-frame}"
    textColor: "{colors.pixel-ink}"
    rounded: "{rounded.xs}"
    padding: 10px
  pixel-titlebar:
    backgroundColor: "{colors.pixel-titlebar}"
    textColor: "{colors.pixel-title-ink}"
    typography: "{typography.pixel-title}"
    height: 60px
    padding: 12px
  pixel-close:
    backgroundColor: "{colors.pixel-titlebar}"
    textColor: "{colors.pixel-violet}"
    height: 48px
    padding: 12px
  pixel-body:
    backgroundColor: "{colors.pixel-paper}"
    textColor: "{colors.pixel-ink}"
    padding: 18px
  pixel-frame-edge:
    backgroundColor: "{colors.pixel-border}"
    textColor: "{colors.pixel-paper}"
    height: 3px
  pixel-statusbar:
    backgroundColor: "{colors.pixel-soft}"
    textColor: "{colors.pixel-muted}"
    height: 14px
  pixel-divider:
    backgroundColor: "{colors.pixel-line}"
    height: 2px
  carousel-nav:
    backgroundColor: "{colors.pixel-nav-bg}"
    textColor: "{colors.pixel-violet}"
    height: 44px
    padding: 8px
  carousel-nav-hover:
    backgroundColor: "{colors.pixel-nav-bg-hover}"
    textColor: "{colors.pixel-violet}"
    height: 44px
    padding: 8px
  toast-error:
    backgroundColor: "{colors.danger-strong}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 18px
---

## Overview

「K-Stream」主張韓系直播平台原生感：深色緊湊、資訊優先。骨架參考 치지직 CHZZK 的深色 feed（`#141517` 底、面階層、SOOP 藍啟用狀態、16:9 縮圖、觀看人數疊縮圖左下、直播頭貼藍色 live ring），主強調與平台識別同用 SOOP 藍 `#0182FF`（啟用狀態、logo 標記與 SOOP 徽章），字體用韓國平台慣用的 Pretendard。畫面不做形象網站式的大標題與氛圍背景，第一屏就是可掃讀的直播列表：誰在播、播什麼、多少人看，一眼可判。

## Colors

- **bg (#141517) / bg-deep (#0E0F10)：** 平台底色與公告條、縮圖疊字底。純中性深灰，不帶色偏，讓縮圖與狀態色自己說話。
- **surface (#1B1C1E) / surface-2 (#202224) / surface-3 (#2E3033)：** 三階面階層，依序用於面板、輸入框與次要按鈕、hover。層次只靠面階層與 1px `line` 邊框，Flat 不用陰影。
- **ink (#F2F3F5)：** 主文字。**muted (#9BA0A8)** 次要文字（頻道名、meta），**faint (#7D838D)** 只用於時間戳、ID 等非關鍵資訊。
- **accent (#0182FF) / accent-bright (#2E9BFF)：** SOOP 藍（原霓虹綠太刺眼，改以 SOOP 品牌藍為主強調），代表「啟用／可行動」：篩選 chip 啟用、主按鈕、「進入直播」按鈕、焦點環、直播頭貼 live ring、IG 未讀標記。藍底一律配白字 `accent-ink`；按鈕/chip 底色用深一階 `accent-strong`（#0B74D6，白字對比 4.68:1），文字、底線、ring、焦點環用亮藍 `accent`/`accent-soft`。
- **live (#E91916)：** LIVE 徽章專用紅（平台慣例的小方角紅徽章），只出現在 LIVE 徽章、直播呼吸點與詳情視窗直播狀態框，不與 accent 藍混用。
- **soop (#0182FF) / twitch / panda：** 平台識別色。SOOP 藍用於 logo 標記與 SOOP 徽章底；Twitch 紫、PandaLive 粉維持徽章識別。Twitch 紫、PandaLive 粉只作徽章識別，不擴散到背景或一般按鈕。

## Typography

- **Pretendard Variable**（CDN）為主字體，韓文與拉丁字形與韓系平台一致；**Noto Sans TC** 作繁中備援，系統字體兜底。
- 緊湊字級：本體 14px、卡片標題 15px/600（兩行截斷）、頻道 meta 13px 次要色、輔助資訊 12px、徽章 11px/800。站名只是頂欄裡 18px 的小 logo 文字，不做 display 大標題。
- 數字（觀看人數、統計）與文字同字體，靠字重區分，不另換展示字體。

## Layout

- 平台式頂欄：最上方 32px 公告細條，公告文字 Typewriter 逐字打出（SOOP 藍閃爍游標、每 30 秒快速刪字重播、分頁不可見跳過、reduced-motion 直接完整顯示，aria-label 提供完整句子）；其下左側 logo（SOOP 藍方形標記 + 站名 + 一行小字說明）、置中 pill 搜尋框（42px 高、深灰面）、右側直播中／收藏統計小標與更新時間小字。窄螢幕搜尋框換到第二行全寬。
- 主導覽是分頁列：桌機 sticky 頂部、啟用分頁藍字加 2px 藍色底線；手機改底部固定導覽列。
- 主播列表是緊湊 feed 網格：手機 1 欄（480px 以上 2 欄）、820px 起 3 欄、1180px 起 4 欄（寬螢幕上限 4 欄），欄距 16px、列距 24px，內容最大寬 1560px。詳情改中央懸浮視窗，網格欄數不因開啟詳情而改變。
- 篩選 chips 是小圓角矩形（6px）深灰面，啟用藍底黑字；更新按鈕靠右。
- 主播詳情：中央懸浮「像素風視窗」（使用者參考圖）：粉色標題列（像素方塊 icon + 像素字體暱稱 + 48px 大 X 關閉鍵）、青色外框、深藍雙層粗邊框與硬陰影、底部狀態列裝飾（粉色長條 + 三小方塊）；內容區白底深紫字，保留狀態、觀看人數、雙平台按鈕、IG 連結與精選圖輪播；直播資訊（LIVE／人數／標題）收斂成緊湊 13px 小字列，主行動按鈕放大為全寬 60px 高、18px 粗體（直播中紅底、離線前往頻道次一階粉紫底，雙平台兩顆都大、上下分明）。開啟 scale 彈跳進場（overshoot cubic-bezier）、關閉縮小淡出，`prefers-reduced-motion` 停用彈跳；點視窗外圍遮罩任意處、Esc、大 X 皆可關閉（全屏容器不攔截點擊、只有視窗本體可互動，確保遮罩點得到），開啟時焦點移至關閉鍵。手機視窗滿寬（留邊距）、內容可捲動。像素風只限此視窗，不擴散整站。
- 圖片牆全部圖片依 IG 貼文更新時間新到舊混排（手動圖排最後），統一 4:5 格、每格底部標主播頭貼/暱稱/日期（左上不標 IG 字樣），影片（reel）顯示縮圖加中央播放角標；IG 通知卡片桌機左圖右文、手機上圖下文。

## Elevation & Depth

Flat：層次靠面階層（bg → surface → surface-2 → surface-3）與 1px 邊框，不用卡片陰影。頁面背景不是全黑平面：頂部一層克制的 SOOP 藍微光暈（12% 透明、固定不隨捲動）疊深藍灰漸層（bg-top → bg，520px 內收完）與 56px 細微網格線（3% 白），只給深度、不搶縮圖；不做彩色光團或動態背景。陰影只留給真正浮起的元素（toast、像素詳情視窗的硬陰影）。像素視窗是全站唯一例外：使用者明確要求仿復古像素視窗（hallmark 原則不做手繪 OS 視窗，此處記錄使用者豁免），其粉/青/深藍只出現在該視窗內，顏色與像素字體皆走 token。

縮圖上的疊字（LIVE 徽章、觀看人數）用實色或半透明黑底小方角標籤，保證在任何照片上可讀；不再用整片漸層壓字，因為標題與頻道資訊已移到縮圖下方。

## Shapes

- 縮圖與圖片圓角 8px、按鈕 8px（小按鈕與 chips 6px）、面板 12px、徽章與疊字標籤 4px 小方角、頭貼圓形、搜尋框全圓 pill。
- 不用大圓角（20px 以上）與全圓按鈕；既有 Tailwind `rounded-3xl/2xl/xl` 以 CSS 覆寫收斂到 12/12/8px。
- 選取中的卡片以縮圖外 2px 藍色描邊表示，不改變尺寸。

## Components

- **streamer-card：** 無外框無陰影。16:9 縮圖（圓角 8px）左上 LIVE 紅徽章、左下半透明黑底觀看人數，右上不標平台（平台只出現在下方 meta）；縮圖下左側 40px 圓形頭貼（直播中 2px 藍色 live ring），右側兩行：直播標題 15px/600 兩行截斷（無標題或離線時顯示暱稱）、頻道名 · 平台 · 觀看人數 13px 次要色（離線改「未開台 · 平台 · ID」）。離線縮圖去飽和加暗，hover 部分恢復。互動細節沿用舊版（使用者要求加回）：滑鼠移到卡片上整卡跟著游標輕微 3D tilt 浮動（±5°、scale 1.03、上浮 4px、封面浮起陰影，移開帶回彈 easing 彈回），封面圖 hover 放大 1.06 並微亮；只在可 hover 的精細指標裝置啟用，觸控不觸發 tilt，`prefers-reduced-motion` 停用，只動 transform/opacity、不用 `transition: all`。tilt 以事件委派綁在卡片容器（篩選/刷新 re-render 後仍有效）；進場動畫結束移除動畫 class、tilting 時解除 animation，避免 forwards 的 transform 蓋掉 tilt。整張卡可點、鍵盤可操作。頭貼備援鏈不變：IG 最新貼文圖 → 手動圖 → 平台大頭貼 → 直播縮圖 → 暱稱首字佔位。
- **filter-chip：** 未啟用 surface-2 底 + muted 字，啟用 accent 藍底 + 白字，6px 圓角、34px 高。
- **button-primary / button-live：** 一般介面皆 accent 藍底白字、8px 圓角。**button-ghost：** surface-2 深灰面。詳情視窗主按鈕永遠顯示且明顯放大（全寬、60px 高、18px/800、3px 深藍邊框 + 像素硬陰影）：直播中「進入直播」紅底白字（LIVE 語意、一眼可點）連直播間，未開台「前往頻道」粉紫底次一階連各平台頻道頁；雙平台主播上下並列 SOOP／Twitch 兩顆大按鈕，標籤加平台名，各自依該平台開台狀態切換樣式，任一平台開台卡片即亮 LIVE、觀看人數取較大者。
- **search-pill：** 頂欄置中，surface-2 底、line 邊框、全圓，focus 時 accent 邊框加 2px 藍色光暈。
- **live-pill / badge-soop / badge-twitch / badge-panda / viewer-overlay：** 4px 小方角標籤；LIVE 紅底白字，觀看人數半透明黑底白字疊縮圖左下。圖片牆標題列的平台徽章改深灰底平台色字。
- **pixel-window（主播詳情）：** 見 Layout；標題列粉底深藍像素字、內容白底、主按鈕放大（直播中紅底、離線粉紫底），輪播圖改方角加深藍邊框以配合像素框。
- **精選圖片 carousel：** 中央主圖、左右鄰圖 3D 透視退後，圖片方角深藍邊框（像素視窗內）、無陰影；左右箭頭是半透明粉白像素方塊（44px、深紫箭頭、hover 加深並放大 1.08），不全黑實心擋圖；下方顯示來源（IG 貼文日期與原貼文連結，或「手動精選圖片」）。自動輪播 3 秒，開啟燈箱時暫停。
- **回到頂端 back-to-top：** 右下 48px 圓鈕、半透明深灰底 + blur，捲動 >400px 淡入，hover 變不透明，手機避開底部導覽（bottom 88px+safe-area），z 60 低於詳情遮罩，reduced-motion 直接跳頂。
- **圖片牆 gallery-thumb：** 依 IG 更新時間降冪的統一比例格、捲入時漸入彈出；底部漸層標主播與日期，reel 中央半透明播放角標；hover 整格上浮 4px 放大 1.02 + 浮起陰影、圖片放大 1.09 微亮、zoom 圖示由 .75 彈到 1，縮放明顯可感。
- **燈箱 lightbox：** 展開/切換彈跳進場（scale .72→1 overshoot cubic-bezier(.34,1.9,.4,1)，reduced-motion 停用）；hover tilt 跟隨滑鼠（perspective rotateX/Y ±6deg + scale 1.03 + 深陰影，移開彈回，觸控不觸發）；按住拖曳圖片跟隨位移帶旋轉（dx*0.04，上限 ±10deg），放開彈回，左右拖超過 70px 切換上/下一張（觸控亦可，開啟時鎖頁面捲動）；短點擊（位移 ≤6px）開該圖片網址（IG 原貼文優先），拖曳放開不觸發跳轉。
- **推薦頁範例圖 request-example：** 表單上方放 SOOP ID 找法截圖（`soop-id-example.svg`，與 index.html 同目錄相對路徑；snapshot push 只收 UTF-8 文字檔，故壓縮 JPEG 以 base64 包進 SVG，manifest 須含此檔），標題「SOOP ID 怎麼找？範例（點圖放大）」，圖片 100% 寬（max 640px）、panel 圓角加 line 邊框、hover 邊框加深，點擊新分頁開原圖；alt 寫明網址中哪段是 ID、後面數字不用填。
- **IG 通知卡片：** 未讀以 accent 藍左側強調條 + 「未讀」標籤表示，不只靠顏色；hover 微上浮 2px。
- **空狀態 / 錯誤狀態 / 骨架：** 空狀態說明下一步並附清除篩選按鈕；骨架卡用 16:9 縮圖比例，與真卡同網格，避免版面跳動。

## Do's and Don'ts

- Do：資訊優先——標題、頻道、平台、觀看人數在縮圖外一眼可讀；直播狀態同時用 LIVE 紅徽章、藍色頭貼 ring 與觀看人數三重訊號，不只靠顏色。
- Do：精選圖片優先自動抓 IG 最新貼文（經後端監控資料），手動圖片只作備援；封面備援鏈尾端永遠接直播縮圖與平台大頭貼，最後才 placeholder，永不破圖。
- Do：互動元素至少 34px 高（主要按鈕 40px）、focus-visible 藍色焦點環、hover/active/disabled 狀態齊全；尊重 `prefers-reduced-motion`。
- Do：保留舊版互動手感——卡片 tilt 跟隨滑鼠浮動、封面 hover 放大、圖片牆 hover 明顯縮放（整格上浮放大 + 圖片 scale 1.09 + zoom 圖示彈出）、按鈕/chip 按下微縮（scale .98/.97）、IG 通知卡 hover 微上浮、貓游標（滑貓貓，只在精細指標且非 reduced-motion 時啟用；位置同時聽 mousemove/pointermove/dragover，拖曳燈箱或後台排序時也跟著指標跑）。動畫只動 transform/opacity，不用 `transition: all`；觸控裝置不觸發 tilt。
- Don't：不要彩色氛圍背景（熔岩燈、多色光團、動態漸層）、不要大標題海報感、不要靜態卡片陰影與大圓角（hover 浮起陰影是互動回饋，例外）——那是形象網站，不是直播平台。背景只允許頂部 SOOP 藍微光暈、深藍灰漸層與細微網格這組低調層次。
- Don't：accent 藍不要與 live 紅混用；Twitch/PandaLive 平台色不要擴散到背景或一般按鈕；SOOP 藍是唯一主強調色。
- Don't：不要用 emoji 當 UI 圖示（用 Material Symbols）；不要直接爬 Instagram 抓圖，一律走後端已推送的貼文資料。

- 管理入口為隱藏路徑：主導覽不顯示管理分頁，管理頁僅能經隱藏路徑進入並以管理密碼登入。
- 手機效能（≤767px，2026-12-23 量測歸因）：直播卡流光在手機改靜態 conic 漸層＋opacity 呼吸（@property 角度動畫逐幀重繪漸層＋blur＋大陰影是手機捲動卡頓主因，8 張直播卡同時重繪）；LIVE 呼吸手機版不動 box-shadow；公告微光手機靜態；詳情開啟時暫停背景動畫。桌機流光旋轉不變。主播卡不要加 content-visibility（paint containment 會裁掉流光/硬陰影溢出）。
