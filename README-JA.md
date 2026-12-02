# MiSTerFPGA_KA-Core

[English](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README.md) / [日本語](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README-JA.md)

> [!CAUTION]
> これらのアーケードコアは、MiSTerFPGA上での個人利用を目的として作成されました。

> [!IMPORTANT]
> I love Taito Z.

- [NIGHT STRIKER](#night-striker-1989)
- [CHASE H.Q.](#chase-hq-1988)
- [Special Criminal Investigation / S.C.I.](#special-criminal-investigation--sci-1989)
- [Continental Circus](#continental-circus-1987)

　　　　　　

# NIGHT STRIKER (1989)

<img src="docs\image\NS01.png" width="45%"> <img src="docs\image\NS02.png" width="45%">\
<img src="docs\image\NS03.png" width="45%"> <img src="docs\image\NS04.png" width="45%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 12MHz | FX68K（FPGA内） |
| サブCPU | 68000 12MHz | FX68K（FPGA内） |
| サウンドCPU | Z80 4MHz | TV80（FPGA内） |
| サウンドチップ | YM2610 8MHz | JT10（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - DIPスイッチに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - ハイスコアの保存に対応

## ゲームサポート機能

 - 自機操作の垂直軸反転に対応
 - 自機操作の位置保持に対応（サターン版に近い挙動です）

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひ[CyberStick](https://www.micomsoft.co.jp/xe1aj-usb.html)で遊んでください！

　　　

# CHASE H.Q. (1988)

<img src="docs\image\CHQ01.png" width="45%"> <img src="docs\image\CHQ02.png" width="45%">\
<img src="docs\image\CHQ03.png" width="45%"> <img src="docs\image\CHQ04.png" width="45%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 12MHz | FX68K（FPGA内） |
| サブCPU | 68000 12MHz | FX68K（FPGA内） |
| サウンドCPU | Z80 4MHz | TV80（FPGA内） |
| サウンドチップ | YM2610 8MHz | JT10（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - DIPスイッチに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - 一部のUSBステアリングコントローラーに対応
 - ハイスコアの保存に対応

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF）。\
　　<img src="docs\image\CHQ002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
　　<img src="docs\image\CHQ001.png" width="15%">

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　

# Special Criminal Investigation / S.C.I. (1989)

<img src="docs\image\SCI01.png" width="45%"> <img src="docs\image\SCI02.png" width="45%">\
<img src="docs\image\SCI03.png" width="45%"> <img src="docs\image\SCI04.png" width="45%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 12MHz | FX68K（FPGA内） |
| サブCPU | 68000 12MHz | FX68K（FPGA内） |
| サウンドCPU | Z80 4MHz | TV80（FPGA内） |
| サウンドチップ | YM2610 8MHz | JT10（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - DIPスイッチに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - 一部のUSBステアリングコントローラーに対応
 - ハイスコアの保存に対応
 - Negro Torino hack バージョンに対応

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF）。\
　　<img src="docs\image\SCI002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
　　<img src="docs\image\SCI001.png" width="15%">

> [!NOTE]
> Recommended way to play :
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　

# Continental Circus (1987)

<img src="docs\image\CC01.png" width="45%"> <img src="docs\image\CC02.png" width="45%">\
<img src="docs\image\CC03.png" width="45%"> <img src="docs\image\CC04.png" width="45%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 12MHz | FX68K（FPGA内） |
| サブCPU | 68000 12MHz | FX68K（FPGA内） |
| サウンドCPU | Z80 4MHz | TV80（FPGA内） |
| サウンドチップ | YM2610 8MHz | JT10（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - DIPスイッチに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - 一部のUSBステアリングコントローラーに対応
 - ハイスコアの保存に対応

- 日本語版修正
  - 日本版では、3D エフェクトがロックされた状態のため、Mameなどのエミュレーターでは常にコースが二重に表示されていました。\
このコアでは、他リージョン版と同様に、日本版も2Dモードとして遊ぶことができます。

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF）。\
　　<img src="docs\image\CC002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。元のロムデータは改変しません。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
　　<img src="docs\image\CC001.png" width="15%">

> [!NOTE]
> Recommended way to play :
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！
