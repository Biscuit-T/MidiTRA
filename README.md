<img src="icon.png" width="96" alt="MiditrackArange 圖示">

# MiditrackArange（MidiTRA）

繁體中文 | [English](README_en.md)

把 MIDI 檔改編成 FINAL FANTASY XIV（FF14）樂器合奏用的版本。

加入歌曲、選好演奏人數（1–8 人），程式就會輸出新的 MIDI 檔：每位演奏者一軌，音高都在遊戲樂器的音域內。打擊軌（有些歌還有人聲軌）會另外保留，不算在人數內。

<a href="https://youtu.be/c90TdK9xkAU"><img src="https://img.youtube.com/vi/c90TdK9xkAU/maxresdefault.jpg" width="560" alt="介紹影片"></a>

▶ [看介紹影片（YouTube）](https://youtu.be/c90TdK9xkAU)

## 下載

到[下載頁](../../releases/latest)，下載檔名以 `MidiTRA` 開頭的 zip。解壓縮就能用，不用安裝。

系統需求：64 位元 Windows 10 或 11，需要 .NET Framework 4（Windows 10、11 已內建）。

## 使用方法

1. 解壓縮 zip。
2. 在 `MidiTRA` 資料夾裡，雙擊 `MiditrackArange.exe`。
3. 加入 MIDI 檔案或資料夾，選擇演奏人數，按「開始」。
4. 成品在 `MidiTRA` 資料夾裡的 `Export` 資料夾。

「更多選項」裡有兩個實驗性功能：

- **自動推薦樂器**：輸出檔案的音軌會自動填入推薦樂器。
- **結果隨機化**：輸出檔案會產生不同編曲方式，不保證品質。

## 注意事項

- 成品不保證完美，請自行斟酌使用。
- 程式不會連上網路，歌曲只在你的電腦上處理。
- 紀錄只留在 `MidiTRA` 資料夾裡：`logs` 是處理失敗的紀錄（有歌曲檔名），`state` 是歌曲清單、設定和完成紀錄（有檔案位置）。
- 這是非官方的個人作品，和 Square Enix 無關。

## 著作權

Copyright (c) 2026 冷凍檸檬派. All rights reserved.

這裡只提供下載，不公開原始碼。使用條件見 [NOTICE.txt](NOTICE.txt)。第三方元件的授權條款在 zip 裡的 `assets\LICENSES` 資料夾。

聯絡：Threads [@lemon_pie193](https://www.threads.com/@lemon_pie193)
