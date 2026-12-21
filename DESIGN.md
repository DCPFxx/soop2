---
version: alpha
name: Midnight Stage
description: SOOP 主播列表的深色設計系統。深炭黑舞台底、米白文字、珊瑚紅強調直播狀態，主播照片是畫面主角；平台色（SOOP 藍、Twitch 紫、PandaLive 粉）只出現在徽章，不做背景。
colors:
  primary: "#FF4D6D"
  bg: "#0F0F13"
  surface: "#17171E"
  surface-2: "#1F1F28"
  surface-3: "#282834"
  line: "#2C2C38"
  ink: "#F5F1EA"
  muted: "#BDB8AE"
  faint: "#9B968D"
  accent: "#FF4D6D"
  accent-hover: "#FF6B87"
  line-strong: "#3A3A48"
  warning: "#FFC078"
  danger-strong: "#B4232E"
  live-hover: "#B91C1C"
  accent-ink: "#20060D"
  accent-soft: "#FF8FA5"
  live: "#E02424"
  soop: "#8FC2FF"
  twitch: "#C4A6FF"
  panda: "#FF9EC6"
  success: "#3ECF8E"
  danger: "#FF8585"
  lava-coral: "#FF4D6D"
  lava-amber: "#FF8A3D"
  lava-teal: "#1F8A7A"
typography:
  display:
    fontFamily: Archivo
    fontSize: 2.5rem
    fontWeight: 800
    lineHeight: 1.15
  heading:
    fontFamily: Archivo
    fontSize: 1.25rem
    fontWeight: 800
    lineHeight: 1.3
  body:
    fontFamily: Noto Sans TC
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.7
  body-sm:
    fontFamily: Noto Sans TC
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: Archivo
    fontSize: 0.8125rem
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: 0.04em
  caption:
    fontFamily: Noto Sans TC
    fontSize: 0.75rem
    fontWeight: 400
    lineHeight: 1.5
  badge:
    fontFamily: Archivo
    fontSize: 0.6875rem
    fontWeight: 800
    lineHeight: 1.4
    letterSpacing: 0.05em
  display-sm:
    fontFamily: Archivo
    fontSize: 1.75rem
    fontWeight: 800
    lineHeight: 1.15
  icon:
    fontFamily: Material Symbols Outlined
    fontSize: 1.25rem
    fontWeight: 400
    lineHeight: 1
rounded:
  xs: 6px
  sm: 10px
  md: 16px
  lg: 20px
  xl: 24px
  full: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  button-ghost:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  button-live:
    backgroundColor: "{colors.live}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  filter-chip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 40px
    padding: 18px
  filter-chip-active:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 40px
    padding: 18px
  input-field:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.md}"
    height: 44px
    padding: 16px
  streamer-card:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: 24px
  badge-soop:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.soop}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 10px
  badge-twitch:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.twitch}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 10px
  badge-panda:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.panda}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 10px
  live-pill:
    backgroundColor: "{colors.live}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 10px
  button-ghost-hover:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  divider:
    backgroundColor: "{colors.line}"
    height: 1px
  divider-strong:
    backgroundColor: "{colors.line-strong}"
    height: 1px
  text-caption:
    textColor: "{colors.faint}"
    typography: "{typography.body-sm}"
  link:
    textColor: "{colors.accent-soft}"
    typography: "{typography.body-sm}"
  status-joined:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.success}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 12px
  text-danger:
    textColor: "{colors.danger}"
    typography: "{typography.body-sm}"
  button-primary-hover:
    backgroundColor: "{colors.accent-hover}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  button-live-hover:
    backgroundColor: "{colors.live-hover}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: 44px
    padding: 20px
  card-hover:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  status-pending:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.warning}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 12px
  toast-error:
    backgroundColor: "{colors.danger-strong}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 22px
  lava-blob-coral:
    backgroundColor: "{colors.lava-coral}"
    rounded: "{rounded.full}"
  lava-blob-amber:
    backgroundColor: "{colors.lava-amber}"
    rounded: "{rounded.full}"
  lava-blob-teal:
    backgroundColor: "{colors.lava-teal}"
    rounded: "{rounded.full}"
---

## Overview

「午夜舞台」把主播列表做成一座深色舞台：背景退到深炭黑，主播的照片與直播狀態站到台前。設計目標是讓人三秒內回答兩個問題——「誰正在直播？」和「我想看的那位在哪？」因此直播中卡片彩度最高、排在最前，離線卡片降低彩度但仍可點；搜尋與篩選 chips 固定在列表上方，找人不必捲動猜測。

視覺個性來自照片本身與珊瑚紅強調色，不靠漸層或玻璃擬態裝飾。背景有一層低調的「熔岩燈」光暈——珊瑚紅、琥珀橘與深青綠色團在深炭黑底上以 26–40 秒週期緩慢漂移，像舞台邊緣的燈光呼吸；它只負責氛圍，永遠退在內容之後。站內既有的跑馬燈公告與滑貓貓游標保留為品牌小趣味，但都服從 `prefers-reduced-motion`。

## Colors

- **bg (#0F0F13)：** 舞台底色。接近黑的中性深色，讓照片與米白文字跳出來；不用藍紫漸層，避免俗套的「科技感」。
- **surface / surface-2 / surface-3：** 三階表面色，依序用於面板、卡片與輸入框、hover 狀態。階梯只差一級亮度，層次靠邊框 `line` 輔助，不靠陰影堆疊。
- **ink (#F5F1EA)：** 米白主文字，在 bg 上對比約 15:1。比純白柔和，長時間看列表不刺眼。
- **muted (#BDB8AE) / faint (#9B968D)：** 次要與輔助文字，在 bg 與 surface 上皆達 WCAG AA（4.5:1 以上）。faint 只用於時間戳、ID 等非關鍵資訊。
- **accent (#FF4D6D)：** 珊瑚紅，唯一的主要強調色。用於主要按鈕、選取狀態、篩選啟用、未讀標記與焦點環。按鈕文字用深色 `accent-ink` 而非白字，確保對比達標。
- **accent-soft (#FF8FA5)：** accent 的淺色版，用於深底上的連結與小標籤文字。
- **live (#E02424)：** 直播專用紅，只出現在 LIVE 徽章、呼吸點與「進入直播」按鈕，看到紅色就等於正在直播，不與其他語意混用。
- **soop (#8FC2FF) / twitch (#C4A6FF) / panda (#FF9EC6)：** 平台識別色，只用在徽章文字。panda 取 PandaLive 品牌粉紅的淺色版，與珊瑚紅 accent（#FF4D6D）拉開明度與彩度，避免徽章被誤認成強調色。刻意不用於背景或大面積色塊，避免畫面被平台色切碎。
- **success / danger：** 狀態色，用於管理後台的推薦狀態與錯誤訊息文字。

## Typography

- **Archivo** 負責拉丁字母、數字與標籤：站名、卡片暱稱、觀看人數、徽章。字重 700–800，帶一點舞台海報的力道。
- **Noto Sans TC** 負責中文內文與說明，行高 1.6–1.7，確保繁中閱讀舒適。
- 字級階梯：display 40px（站名，隨視窗縮放）→ heading 20px（區塊標題、卡片暱稱）→ body 16px → body-sm 14px → label 13px。階梯間距明確，不用相近字級假裝層次。
- 不使用 Inter：它是 AI 生成介面的預設臉，辨識度低；Archivo + Noto Sans TC 的組合更貼合「直播舞台 + 繁中社群」的個性。

## Layout

- 內容最大寬度 1240px，左右 padding 16–24px。間距遵循 4/8px 節奏：元件內 8–16px、區塊間 24–40px。
- 主播列表是圖片優先的卡片網格：手機單欄（480px 以上兩欄）、桌機三欄，卡片封面固定 4:5 直式比例，與 IG 貼文圖的常見比例一致，裁切最少。
- 頂部 header 顯示站名、直播中人數與收藏總數、最後更新時間；主導覽 sticky 在桌機頂部，手機改為底部固定導覽列，拇指好按。
- 列表上方工具列：搜尋框 + 篩選 chips（全部 / 直播中 / SOOP / Twitch / PandaLive）+ 更新按鈕，篩選即時生效、不打 API。
- 主播詳情：桌機是右側欄（420px，sticky 停在頂部下方，點列表下方主播時不必滑回上面；側欄容器用 `overflow: clip` 裁切展開動畫、不破壞 sticky），手機是底部抽屜（最高 88dvh）加遮罩，有明確關閉按鈕與 Esc 支援。
- 圖片牆用 CSS columns 做 masonry 感排版，圖片比例在 4:5、1:1、3:4 間交錯；IG 通知卡片桌機左圖右文、手機上圖下文。

## Elevation & Depth

深色介面的層次主要靠表面色階與 1px 邊框，不靠大陰影。陰影只用在真正浮起的元素：卡片 hover、手機導覽列、抽屜、燈箱、toast，統一用 `0 16px 40px rgba(0,0,0,.45)` 的柔和深影。

卡片封面底部有一層黑色漸層壓字（透明到 88% 黑），保證暱稱與觀看人數在任何照片上都讀得清楚；這是功能性漸層，不是裝飾性彩色漸層。

熔岩燈背景固定在最底層（`z-index: 0`，內容在其上、`pointer-events: none`）：3–4 個大面積色團（lava-coral / lava-amber / lava-teal）以 60–90px 模糊、低透明度（.11–.18）呈現，只用 `transform` 做緩慢漂移與縮放，不觸發重排。面板與卡片維持不透明表面色，內文不直接壓在亮色團上，文字對比維持 WCAG AA；手機上光暈整體降到 55% 強度，`prefers-reduced-motion` 時完全靜止。

## Shapes

- 卡片圓角 20px、面板 24px、輸入框 14px、圖片縮圖 16px。
- 按鈕、chips、徽章、頭像一律全圓（999px），與直式照片卡的俐落感形成對比，也暗示「可點」。
- 選取中的卡片用 2px accent 描邊表示，不改變尺寸，避免版面跳動。

## Components

- **streamer-card：** 整張卡可點、鍵盤可操作（Enter/空白鍵）。左上 LIVE/離線徽章、右上平台徽章、底部頭像 + 暱稱 + 觀看人數或 ID。頭像依序取 IG 最新貼文圖、手動圖片第一張、平台大頭貼、直播縮圖（開台中時；平台大頭貼常 404 或為空白預設圖，故真人照片優先），載入失敗自動換下一張，全部沒有才顯示暱稱首字圓形佔位；圖片牆區塊標題頭像共用同一邏輯。hover 時照片微放大、卡片上浮 4px；離線卡片照片降彩度，hover 時部分恢復。
- **filter-chip：** 未啟用為 surface 底 + muted 字，啟用為 accent 底 + 深色字；高度 40px，符合觸控目標。
- **button-primary / button-ghost / button-live：** 主要動作珊瑚紅、次要動作深灰底、進入直播專用直播紅。三者高度皆 44px、全圓，含 hover 與 active（微縮）狀態。詳情欄主按鈕永遠顯示：直播中為 button-live「進入直播」（含呼吸紅點）連直播間，未開台改 button-ghost「前往頻道」連各平台頻道頁（SOOP station、Twitch、PandaLive channel），確保沒直播也能進頻道。雙平台主播（如金牛奶 SOOP + Twitch）維持一張卡，詳情欄並列 SOOP 與 Twitch 兩顆按鈕，標籤加平台名（「進入直播（SOOP）」「前往頻道（Twitch）」），各自依該平台開台狀態切換樣式；任一平台開台卡片即亮 LIVE，觀看人數取開台平台中較大者。
- **input-field：** surface-2 底、line 邊框，focus 時 accent 邊框加 3px 光暈；placeholder 用 faint。
- **live-pill / badge-soop / badge-twitch / badge-panda：** 小型全圓徽章，半透明深底確保壓在照片上仍可讀。
- **精選圖片 carousel：** 中央主圖、左右鄰圖以 3D 透視退後；下方顯示圖片來源（IG 貼文日期與原貼文連結，或「手動精選圖片」）。自動輪播 3 秒，開啟燈箱時暫停。
- **IG 通知卡片：** 未讀以 accent 左側強調條 + 「未讀」標籤表示，不只靠顏色；圖片放大到 4:5 直式，與精選圖片一致。
- **空狀態 / 錯誤狀態 / 骨架：** 空狀態說明下一步能做什麼並附清除篩選按鈕；錯誤狀態附重新載入；載入用固定比例骨架卡，避免版面跳動。

## Do's and Don'ts

- Do：讓照片當主角，介面元素退後；直播狀態永遠用 live 紅，且只用在直播語意。
- Do：精選圖片優先自動抓 IG 最新貼文（經後端監控資料），手動圖片只作備援；封面備援鏈尾端永遠接直播縮圖（開台中時）與平台大頭貼，IG／手動圖全部失效時退到真圖，最後才 placeholder，永不出現破圖或人形佔位。
- Do：所有互動元素至少 40px 高、要有 focus-visible 焦點環、hover/active/disabled 狀態齊全。
- Do：尊重 `prefers-reduced-motion`，關閉跑馬燈、傾斜、縮放與熔岩燈漂移動畫。
- Do：熔岩燈光暈保持低調——低透明度、大模糊、慢週期，只當舞台氛圍，不與照片和直播狀態搶注意力。
- Don't：不要紫藍漸層、不要到處玻璃擬態、不要卡片套卡片、不要彩色背景上放灰字。
- Don't：不要用 Inter 包辦所有文字，不要每個標題都放圓角 icon 磚，不要用 emoji 當 UI 圖示（用 Material Symbols）。
- Don't：不要直接爬 Instagram 抓圖；一律走後端已推送的貼文資料。
- Don't：平台色不要擴散到背景或按鈕；accent 不要與 live 紅混用。
- Don't：熔岩燈不要變成紫藍漸層、不要提高到干擾閱讀的亮度、不要讓內文直接壓在亮色團上。
