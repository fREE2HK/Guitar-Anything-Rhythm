# Guitar Anything Rhythm `v 0.1`

> **Anything Can Drive the Beat** —— A pure front-end, browser-audio-driven 3-string guitar rhythm game inspired by Konami *GuitarFreaks*.

[English](https://www.google.com/search?q=%23features) | [繁體中文](https://www.google.com/search?q=%23%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%E8%AA%AA%E6%98%8E)

* **Play Online (Guitar Anything Rhythm)**: [https://free2hk.github.io/Guitar-Anything-Rhythm/](https://www.google.com/search?q=https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **GitHub Repository**: <https://github.com/fREE2HK/Guitar-Anything-Rhythm>
* **Related Project (Pulse Anything Rhythm)**: <https://free2hk.github.io/>

* **Recommended Browsers**: Desktop **Google Chrome** or **Microsoft Edge** on Windows / macOS (full support for browser tab audio capture and low-latency Web Audio API)

## Features

### 1. Three Audio Sources — Play Anywhere

* **Built-in Synth Tracks (12 Original Tracks)**: Ready to play immediately with no file uploads or permissions required, featuring 12 synthesized electronic tracks from 92 to 160 BPM.

* **Local Audio Files**: Supports `MP3`, `WAV`, `OGG`, `M4A`, and more. Real-time spectral energy analysis automatically generates 3-string note charts synced to your music.

* **Browser Tab Audio Capture**: On `https://` pages, capture live audio from any other browser tab (such as YouTube or Spotify Web) and play along to the beat. You can also customize the displayed track title via the **Set Track Name** (`設定曲名`) button at the top.

### 2. GuitarFreaks-Style Bottom-to-Top 3-String Gameplay

* **Bottom-to-Top Scrolling**: Notes spawn at the bottom of the fretboard and travel upward toward the top judgment line, faithfully following the classic *GuitarFreaks* layout.

* **Hold Frets + Strum (`S` `D` `F` + `ENTER`)**: Hold the matching string key(s) (`S`, `D`, `F`)—including single notes and multi-string chords—and press `ENTER` (or tap the on-screen `ENTER` strum bar) when the notes reach the top judgment line.

* **Full Spectrum Mode**: Uses real-time FFT spectral flux detection to map `S` (`20–240 Hz`), `D` (`240–1,400 Hz`), and `F` (`1,400–7,500 Hz`) across the 3 strings.

* **Pure Vocal Mode (`300–3,600 Hz`)**: Filters out heavy sub-bass kicks and high-frequency cymbals to focus purely on vocal frequencies (`S`: `300–850 Hz`, `D`: `850–1,800 Hz`, `F`: `1,800–3,600 Hz`).

### 3. Random Cheer Beat (`SPACE`)

* **2 Times Every 60 Seconds**: Independently of audio frequency detection, a glowing guitar-shaped **Cheer Beat (`SPACE!`)** randomly spawns twice within each 60-second window on any string (`S`, `D`, or `F`).

* **Crowd Cheer SFX**: Pressing `Spacebar` when it reaches the judgment line awards bonus points (`GUITAR PERFECT!` / `GUITAR GOOD!` / `CHEER OK!`), triggers golden particle bursts, and plays a synthesized **2-second crowd cheer sound effect**.

### 4. Six Selectable Instrument & Sound Effects

Each instrument outputs a unified, high-contrast signature Web Audio sound when strumming:

* **Arcade Beat (`街機鼓擊`)** *(Default)*: Punchy non-guitar electronic percussion synth hit.

* **Acoustic Guitar (`民謠結他`)**: Bright steel-string pluck with plectrum click and wooden body resonance.

* **Classical Guitar (`古典結他`)**: Warm, mellow nylon-string finger pluck.

* **Electric Guitar (`電結他`)**: Overdriven rock power-chord crunch with tube clipping and cabinet EQ.

* **Ukulele (`烏克麗麗`)**: High-pitched, light, bouncy nylon pluck.

* **Bass Guitar (`低音結他`)**: Deep sub-fundamental and punchy electric bass growl.

### 5. Five Difficulty Levels

| Difficulty | Cooldown | Max Notes / Frame | Default Speed | Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| **Easy** | `0.68s` | 1 | `380 px/s` | Relaxed sampling for learning fret + strum timing | 
| **Normal** | `0.30s` | 2 | `520 px/s` | Balanced default experience | 
| **Hard** | `0.18s` | 2 | `650 px/s` | Fast upward scrolling & dense onset triggers | 
| **Nightmare (`惡夢`)** | `0.12s` | 3 | `720 px/s` | High-density 3-string chord drops | 
| **Hell (`地獄 最變態`)** | `0.09s` | 3 | `790 px/s` | Extreme speed and rapid chord strumming | 

### 6. Lookahead Audio Sync, Visuals & Konami Code

* **Audio Lookahead Sync**: Uses a Web Audio delay buffer so audio beats align precisely with notes reaching the top judgment line, with **100 ms** step adjustments from `-1000 ms` (advance) to `+1000 ms` (delay).

* **Independent Dual Volume**: Automatically sets Main Volume to `40%` for Built-in Synth / Local Audio Files and `0%` for Browser Tab Capture. Instrument & cheer SFX toggle and volume are routed independently.

* **Enhanced Visual Feedback & Autoplay**: Features vibrating strings, high-intensity particle bursts, shockwave rings, `FEVER` (20+ combo) / `SUPER FEVER` (50+ combo) edge auras, and a hidden **Autoplay Mode** unlocked via the Konami Code (`↑ ↑ ↓ ↓ ← → ← → B A`) before starting.

## How to Play

1. **Choose an Audio Source**: Select **Built-in Synth** (`內建電音`), upload a **Local Audio File** (`本機音樂檔`), or click **Browser Tab** (`瀏覽器分頁`) and check **"Share tab audio"** in the prompt.

2. **Pick Instrument & Difficulty**: Select your preferred instrument sound (e.g., **Arcade**, **Electric Guitar**, **Acoustic**, **Bass**), spectrum mode, and difficulty.

3. **Play**: Click **Start** (`開始遊戲`). As notes travel from bottom to top, **hold** the matching string key(s) (`S`, `D`, `F`) and press **`ENTER`** to strum at the top judgment line.

4. **Hit the Cheer Beat**: Whenever a glowing guitar **Cheer Beat** appears (twice per minute), press **`SPACE`** at the judgment line to trigger the crowd cheer!

## Credits & License

* **Game Framework Concept**: `fREE2HK`

* **Last Updated**: `2026/12/06 TIME: 22:01` (`v 0.1`)

* All visual effects and HTML/JS source code in this game were created by AI purely for personal entertainment and must not be used for commercial purposes.

* Anyone is welcome to modify, copy, or redistribute this HTML game, provided that the original game framework creator's name (`fREE2HK`) is retained.

# 繁體中文說明

> **萬物皆可擷取節奏** —— 延續自 *Pulse Anything Rhythm*，一款靈感取自 Konami *GuitarFreaks*、由瀏覽器音訊即時驅動的純前端三弦結他節奏遊戲。

* **線上遊玩（Guitar Anything Rhythm）**：[https://free2hk.github.io/Guitar-Anything-Rhythm/](https://www.google.com/search?q=https://free2hk.github.io/Guitar-Anything-Rhythm/)
* **GitHub 儲存庫**：<https://github.com/fREE2HK/Guitar-Anything-Rhythm>
* **原版關聯專案（Pulse Anything Rhythm）**：<https://free2hk.github.io/>

* **建議瀏覽器**：Windows / macOS 桌面版 **Google Chrome** 或 **Microsoft Edge**（完整支援分頁音訊擷取與低延遲 Web Audio API）

## 遊戲特點

### 1. 三種音樂來源，隨時開打

* **內建電音（12 首原創曲目）**：無需上傳檔案或任何權限，內建 92–160 BPM 多種電子風格合成曲目，開啟即可試玩。

* **本機音樂檔**：支援匯入 `MP3`、`WAV`、`OGG`、`M4A` 等常見音訊格式，系統會即時分析音訊頻譜能量並自動生成三弦譜面。

* **瀏覽器分頁音訊擷取**：在 `https://` 網址下，可透過「擷取瀏覽器分頁音訊」直接同步另一個分頁播放的音樂（如 YouTube、Spotify Web 等），並可透過頁面上方的「設定曲名」自訂顯示曲目名稱。

### 2. Konami GuitarFreaks 風格：由下而上 × 三弦按壓彈奏

* **由下而上捲動**：拍子從畫布底部向上移動至頂部判定線，呈現經典 *GuitarFreaks* 街機手感。

* **長按弦鍵 + `ENTER` 彈奏**：長按對應弦鍵（`S`、`D`、`F`，支援單弦與多弦和弦）後，於音符到達頂部判定線時按下 **`ENTER`**（或點擊上方跨越三弦的 `ENTER 彈奏` 按鈕）完成彈奏。

* **全頻段模式**：透過即時 FFT 頻譜分析偵測能量突波，將低頻（`S`：20–240 Hz）、中頻（`D`：240–1,400 Hz）與高頻（`F`：1,400–7,500 Hz）對應至三條弦。

* **純人聲頻段模式（300–3,600 Hz）**：過濾低頻大鼓與高頻鈸聲，專注擷取歌曲人聲頻譜（`S`：300–850 Hz、`D`：850–1,800 Hz、`F`：1,800–3,600 Hz）作為拍子輸出依據。

### 3. 隨機歡呼拍子（`SPACE`）

* **每 60 秒隨機出現 2 次**：不受音訊頻段生成影響，每分鐘內會隨機於 `S`、`D` 或 `F` 任一弦出現兩次結他樣式的**歡呼拍子（`SPACE!`）**。

* **歡呼聲音效**：於判定線按下鍵盤 **`SPACE`（空格鍵）** 即可獲得高額加分（`GUITAR PERFECT!`／`GUITAR GOOD!`／`CHEER OK!`），並觸發金色粒子噴發與長達 **2 秒的歡呼聲音效**。

### 4. 六種樂器與音效自由切換

所有樂器均以純 Web Audio API 即時合成，點擊左側按鈕即可試聽，每種樂器輸出各自鮮明統一的代表性音色（不再依弦位區分音高）：

* **街機鼓擊（Arcade）** *（預設選項）*：有別於結他的清脆電子合成打擊音效。

* **民謠結他（Acoustic Guitar）**：明亮鋼弦撥奏感與木箱共鳴。

* **古典結他（Classical Guitar）**：溫潤柔和的尼龍弦指彈音色。

* **電結他（Electric Guitar）**：強力和弦搭配高增益破音（Overdrive）與音箱濾波。

* **烏克麗麗（Ukulele）**：高音清脆、短促彈跳的輕快音色。

* **低音結他（Bass）**：厚實深沉的低頻與顆粒感。

### 5. 五段難度分級

| 難度 | 冷卻間隔 | 單幀最多落鍵 | 預設上行速度 | 備註 | 
| ----- | ----- | ----- | ----- | ----- | 
| **簡單 Easy** | `0.68s` | 1 顆 | `380 px/s` | 節奏舒緩，適合熟悉按弦與彈奏節奏 | 
| **標準 Normal** | `0.30s` | 2 顆 | `520 px/s` | 預設均衡體驗 | 
| **困難 Hard** | `0.18s` | 2 顆 | `650 px/s` | 高速上行與密集突波判定 | 
| **惡夢** | `0.12s` | 3 顆 | `720 px/s` | 高密度三弦和弦挑戰 | 
| **地獄 最變態** | `0.09s` | 3 顆 | `790 px/s` | 極限速度與高頻率彈奏 | 

### 6. 音訊預讀同步、強化特效與自動模式

* **音訊預讀同步**：利用 Web Audio 延遲緩衝讓音樂與音符到達頂部判定線精準對齊，支援以 **100 ms** 為區隔進行 `-1000 ms`（提前）至 `+1000 ms`（延遲）微調。

* **雙軌獨立音量**：切換至「內建電音」或「本機音樂檔」時主音量自動設為 `40%`；切換至「瀏覽器分頁」時主音量自動設為 `0%`。樂器與歡呼音效開關及音量獨立輸出，不受主音量影響。

* **強化視覺與自動遊玩彩蛋**：擊中時觸發強烈發光粒子爆裂、多重衝擊環、弦線震動與 `FEVER`（20 連擊）／`SUPER FEVER`（50 連擊）邊框光暈；在遊戲開始前輸入 **Konami Code**（`↑ ↑ ↓ ↓ ← → ← → B A`）可切換 **Autoplay Mode**。

## 玩法說明

1. **選擇音樂來源**：在左側「1. 選擇音樂來源」挑選 **內建電音**、上傳 **本機音樂檔**，或點擊 **瀏覽器分頁** 並於彈窗中勾選「分享分頁音訊」。

2. **選擇音效與難度**：挑選喜歡的樂器音效（街機鼓擊或各式結他）、頻段模式與難度。

3. **按弦彈奏**：點擊 **開始遊戲**，當拍子由下而上接近頂部判定線時，**長按**對應的 `S`、`D`、`F` 弦鍵，再按 **`ENTER`** 完成彈奏。

4. **歡呼拍子**：看到結他樣式的歡呼拍子到達頂部判定線時，按下 **`SPACE`** 觸發歡呼與加分！

## 聲明與授權

* **遊戲框架構思**：`fREE2HK`

* **最後更新日期**：`2026/12/06 TIME: 22:01`（`v 0.1`）

* 此遊戲呈現效果及 HTML 程式碼均由 AI 製作，純粹自娛並不能作為商業用途。

* 歡迎任何人自行修改、複製或發布此 HTML 遊戲，同時請保留原遊戲框架構思者名稱（`fREE2HK`）。