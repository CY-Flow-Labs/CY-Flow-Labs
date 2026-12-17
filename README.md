# CY Flow Labs

我自己組了一台 Voron，也寫了一個能在瀏覽器裡跑的 CNC 模擬器。這裡記錄我怎麼用 AI 協助設計、從試印找出問題，再把改動拿回機台驗證。

I build tools for CNC simulation and document what happens at the printer, from a first layer to a finished part.

**[看 Voron 實印紀錄](https://github.com/CY-Flow-Labs/formbot-voron-2.4-r2-ultra-300/blob/main/WORKFLOW.md) · [試玩 CNC 模擬器](https://cy-flow-labs.github.io/cnc-route-studio/?demo=fixture)**

## Voron 2.4 · 讓舊手機接手縮時攝影

一盤黑色 ABS 印出手機架雙臂、消光罩與鎖座，機台記錄送絲 **29.957 m**。我把這筆數據和切片估重、試裝結果分開記，方便下一次改版時比對。

- [從組裝到首印 · Bilingual build log](https://github.com/CY-Flow-Labs/formbot-voron-2.4-r2-ultra-300) — Formbot Ultra 300、Klipper、Cartographer
- [AI 輔助建模、排程與耗料 · Print workflow](https://github.com/CY-Flow-Labs/formbot-voron-2.4-r2-ultra-300/blob/main/WORKFLOW.md) — phone monitoring, time-lapse and filament records

## CNC Route Studio · 快移會撞到夾具嗎？

在[互動範例](https://cy-flow-labs.github.io/cnc-route-studio/?demo=fixture)改第 4 行的高度，看看第 5 行的快移警告怎麼變。範例使用合成資料，不用上傳自己的加工檔。

Compare two Fanuc-style programs and inspect toolpaths in 3D. Use this for education and preflight checks. Verify real setups independently.

[原始碼](https://github.com/CY-Flow-Labs/cnc-route-studio) · [English quick start](https://github.com/CY-Flow-Labs/cnc-route-studio/blob/main/QUICKSTART.md) · [Releases](https://github.com/CY-Flow-Labs/cnc-route-studio/releases) · [Tests](https://github.com/CY-Flow-Labs/cnc-route-studio/actions/workflows/ci.yml)

## [AutoLISP PCAP Diamond Electrode Generator](https://github.com/CY-Flow-Labs/autolisp-pcap-diamond-electrode)

**Experimental** · A parameterized AutoLISP tool for generating two-layer PCAP diamond electrodes, Ag fan-out, laser-isolation paths and FPC pin guides.

**實驗性程式** · 參數化的 AutoLISP 雙層 PCAP 菱形感測器產生器，包含 ITO 電極、Ag fan-out、laser isolation 與 FPC pin 輔助線。

Geometry regression checks are available; AutoCAD/BricsCAD host validation is still in progress. Not fabrication-ready.

點對點幾何已完成回歸比對；AutoCAD／BricsCAD 實機驗證仍在進行，不可直接用於量產或加工。

[View source and usage →](https://github.com/CY-Flow-Labs/autolisp-pcap-diamond-electrode)

## In development

### Cyclonic

A focused Android audio workspace designed for reliable recording and a clear everyday workflow.

**Status:** Preparing for release · More information coming soon

[Privacy policy →](https://cy-flow-labs.github.io/cyclonic-privacy/)

## Principles

- Local-first where practical
- Clear limits and safety notes
- Reproducible builds and tests
- Privacy-conscious product design

## Contact

For feedback or collaboration, please use the relevant repository's issue tracker.

若要提供建議或討論合作，請使用對應專案的 Issues。
