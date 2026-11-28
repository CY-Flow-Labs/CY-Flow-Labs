<div align="center">

# CY Flow Labs

**Practical software for real-world workflows.**  
為真實工作流程打造實用軟體。

[Projects](#featured-projects) · [About](#about) · [Contact](#contact)

</div>

## About

We build focused, local-first tools for engineering and everyday workflows—currently across CNC simulation, experimental CAD automation and mobile applications.

我們專注於把複雜工作流程整理成清楚、可靠的本地優先工具，目前涵蓋 CNC 模擬、實驗性 CAD 自動化與行動應用。

Our current open-source maintenance focus is **CNC Route Studio**. We publish source, track changes, review reported problems, and keep examples synthetic so contributors can reproduce issues without sharing production NC files.

目前的開源維護重點是 **CNC Route Studio**：公開原始碼與版本變更，透過 Issues 收集可重現問題，並使用合成範例保護實際加工資料。

## Featured projects

### [CNC Route Studio](https://github.com/CY-Flow-Labs/cnc-route-studio)

An offline-first, Fanuc-style 3+1-axis CNC route simulator and program preflight tool.

**Current public version: v1.15.0** · [CI](https://github.com/CY-Flow-Labs/cnc-route-studio/actions/workflows/ci.yml) · [Roadmap](https://github.com/CY-Flow-Labs/cnc-route-studio/blob/main/ROADMAP.md) · [Contributing](https://github.com/CY-Flow-Labs/cnc-route-studio/blob/main/CONTRIBUTING.md)

離線優先的 Fanuc 類 3+1 軸 CNC 刀路模擬與程式預檢工具。

- Compare two NC programs with dual-color 3D toolpaths
- Inspect coordinate systems, tool offsets, macros, stock and fixtures
- Flag travel, rapid-entry and collision risks before machine-side verification
- Process imported NC programs locally in the browser

[View source and setup guide →](https://github.com/CY-Flow-Labs/cnc-route-studio)

### [AutoLISP PCAP Diamond Electrode Generator](https://github.com/CY-Flow-Labs/autolisp-pcap-diamond-electrode)

**Experimental** · A parameterized AutoLISP tool for generating two-layer PCAP diamond electrodes, Ag fan-out, laser-isolation paths and FPC pin guides.

**實驗性程式** · 參數化的 AutoLISP 雙層 PCAP 菱形感測器產生器，包含 ITO 電極、Ag fan-out、laser isolation 與 FPC pin 輔助線。

Geometry regression checks are available; AutoCAD/BricsCAD host validation is still in progress. Not fabrication-ready.

點對點幾何已完成回歸比對；AutoCAD／BricsCAD 實機驗證仍在進行，不可直接用於量產或加工。

[View source and usage →](https://github.com/CY-Flow-Labs/autolisp-pcap-diamond-electrode)

### [Formbot Voron 2.4 R2 Ultra 300](https://github.com/CY-Flow-Labs/formbot-voron-2.4-r2-ultra-300)

A bilingual build log for the Taiwan 110 V kit, covering assembly, Manta M8P V2.0 wiring, Cartographer homing checks and the first PLA print.

台灣 110 V 套件的中英文組裝紀錄，包含機構組裝、Manta M8P V2.0 接線、Cartographer 歸零檢查與 PLA 首印實測。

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
