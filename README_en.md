# MiditrackArange (MidiTRA)

[繁體中文](README.md) | English

Arranges MIDI files for ensemble performance with the instruments in FINAL FANTASY XIV (FF14).

Add your songs, choose the number of players (1–8), and the program writes new MIDI files: one track per player, with every note inside the range of the in-game instruments. Percussion tracks, and in some songs a vocal track, are kept as extra tracks and do not count towards the number of players.

## Download

Get the zip file whose name starts with `MidiTRA` from the [download page](../../releases/latest). Unzip it and it is ready to use. Nothing needs to be installed.

Requirements: 64-bit Windows 10 or 11, and .NET Framework 4 (already included in Windows 10 and 11).

## How to use

1. Unzip the file.
2. Open the `MidiTRA` folder and double-click `MiditrackArange.exe`.
3. Add MIDI files (加入檔案) or a folder (加入資料夾), choose the number of players (演奏人數), and click Start (開始).
4. The results are in the `Export` folder inside the `MidiTRA` folder.

The program's window is in Traditional Chinese only. This is what the labels mean:

| Label | Meaning |
|---|---|
| 加入檔案 / 加入資料夾 | Add files / Add a folder |
| 演奏人數 | Number of players |
| 更多選項 | More options |
| 自動推薦樂器 | Suggest instruments (experimental): fills in a suggested instrument for each output track |
| 結果隨機化 | Randomize results (experimental): arranges the song in a different way; quality is not guaranteed |
| 開始 | Start |
| 本首完成後暫停 | Pause after the current song |
| 立即停止 | Stop now; nothing is saved for the current song |
| 開啟輸出資料夾 | Open the output folder |
| 移除單曲 / 清空歌曲 | Remove the selected songs / Clear the list |
| 原始軌數 | Number of tracks in the original |
| 處理方式：維持 / 縮減 / 擴充 | Method: keep / reduce / expand the number of tracks |
| 狀態：等待 / 處理中 / 已停止 | Status: waiting / processing / stopped |
| 完成 / 失敗 | Done / Failed |
| 完成（低於目標軌數） | Done, with fewer tracks than players |
| 用時 | Time taken |

## Please note

- Results are not guaranteed to be perfect. Please use your own judgement.
- The program does not connect to the internet. Your songs are processed only on your computer.
- Records stay in the `MidiTRA` folder: `logs` has records of songs that failed (with their file names), and `state` has the song list, the settings and records of finished songs (with file locations).
- This is an unofficial personal project and is not affiliated with Square Enix.

## Copyright

Copyright (c) 2026 冷凍檸檬派. All rights reserved.

This page only offers the download. The source code is not public. The terms of use are in [NOTICE.txt](NOTICE.txt). The licences of third-party components are in the `assets\LICENSES` folder inside the zip.

Contact: Threads [@lemon_pie193](https://www.threads.com/@lemon_pie193)
