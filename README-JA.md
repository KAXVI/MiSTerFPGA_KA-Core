# MiSTerFPGA_KA-Core

[English](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README.md) / [日本語](https://github.com/KAXVI/MiSTerFPGA_KA-Core/blob/main/README-JA.md)

> [!CAUTION]
> これらのアーケードコアやコンソールコアは、MiSTerFPGA上での個人利用を目的として作成されました。

> [!IMPORTANT]
> I love Taito Z.

- [NIGHT STRIKER (1989)](#night-striker-1989)
- [CHASE H.Q. (1988)](#chase-hq-1988)
- [Special Criminal Investigation / S.C.I. (1989)](#special-criminal-investigation--sci-1989)
- [Continental Circus (1987)](#continental-circus-1987)
- [Aqua Jack (1990)](#aqua-jack-1990)
- [Racing Beat (1991)](#racing-beat-1991)
- [Power Wheels / Double Axle (1991)](#power-wheels--double-axle-1991)

> [!IMPORTANT]
> I love Taito's Racing game.

- [Ground Effects / Super Ground Effects (1992)](#ground-effects--super-ground-effects-1992)

> [!IMPORTANT]
> I love Taito. I love Namco.

- [Let's! TV Play Classic (2006)](#lets-tv-play-classic-2006)

　　　<!-- ******************************************************************** -->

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

## サポート

| Region | Setname |
|-|-|
| Night Striker (World) | nightstr |
| Night Striker (Japan) | nightstrj |
| Night Striker (US) | nightstru |

## ゲームサポート機能

 - 自機操作の垂直軸反転に対応
 - 自機操作の位置保持に対応（サターン版に近い挙動です）

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひ[CyberStick](https://www.micomsoft.co.jp/xe1aj-usb.html)で遊んでください！

　　　<!-- ******************************************************************** -->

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

## サポート

| Region | Setname |
|-|-|
| Chase H.Q. (World) | chasehq |
| Chase H.Q. (Japan) | chasehqj |
| Chase H.Q. (Japan, Upright) | chasehqju |
| Chase H.Q. (US) | chasehqu |

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs\image\CHQ002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
元のロムデータは改変しません。\
　　<img src="docs\image\CHQ001.png" width="15%">

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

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

## サポート

| Region | Setname |
|-|-|
| S.C.I. (World set 2) | sci |
| S.C.I. (World set 1) | scia |
| S.C.I. (Japan) | scij |
| S.C.I. (US) | sciu |
| S.C.I. (Negro Torino hack) | scin |

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs\image\SCI002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
元のロムデータは改変しません。\
　　<img src="docs\image\SCI001.png" width="15%">

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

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

## サポート

| Region | Setname |
|-|-|
| Continental Circus (World) | contcirc |
| Continental Circus (Japan) | contcircj |
| Continental Circus (US set 1) | contcircu |
| Continental Circus (US set 2) | contcircua |

- 日本語版修正\
  日本版では、3D エフェクトがロックされた状態のため、Mameなどのエミュレーターでは常にコースが二重に表示されていました。\
このコアでは、他リージョン版と同様に、日本版も2Dモードとして遊ぶことができます。

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs\image\CC002.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
元のロムデータは改変しません。\
　　<img src="docs\image\CC001.png" width="15%">

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

# Aqua Jack (1990)

<img src="docs\image\AJ01.png" width="45%"> <img src="docs\image\AJ02.png" width="45%">\
<img src="docs\image\AJ03.png" width="45%"> <img src="docs\image\AJ04.png" width="45%">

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
 - RTL回路によってアーケード版の色味を再現

## サポート

| Region | Setname |
|-|-|
| Aqua Jack (World) | aquajack |
| Aqua Jack (Japan) | aquajackj |
| Aqua Jack (US) | aquajacku |

## ゲームサポート機能

 - パレットの選択（Arcade/RGB Direct）\
Mameなどのエミュレーターでは、色味に補正をかけるカスタムチップがエミュレートできていないため、出力されたRGB信号をそのまま表示していることから、アーケード版とは大きく色味が異なります。（特に目立つのはタイトルロゴとステージ1でしょう）\
この機能では、コアでカスタムチップを再現してアーケード版の色味に補正した「Arcade」と、RGB信号の出力そのままの「RGB Direct」を、リアルタイムに表示切り替えできます。\
この機能はOSDで設定できます（デフォルトはArcade）。\
元のロムデータは改変しません。\
  　\
  Arcade\
  <img src="docs/image/AJA01.png" width="30%"> <img src="docs/image/AJR01.png" width="30%">\
  RGB Direct\
  <img src="docs/image/AJA02.png" width="30%"> <img src="docs/image/AJR02.png" width="30%">
  　\
 - オートファイア機能\
この機能を有効にすると、ボタンを幼くても自機が常にバルカン砲で攻撃するようになり、HUDのようにAUTO FIREと表示されます。特にCyber Stickでプレイするときは手元のボタンの数が足らないことがあるため、サポート機能としてお使いください。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs/image/AJ001.png" width="15%">

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひ[CyberStick](https://www.micomsoft.co.jp/xe1aj-usb.html)で遊んでください！

　　　<!-- ******************************************************************** -->

# Racing Beat (1991)

<img src="docs\image\RB01.png" width="45%"> <img src="docs\image\RB02.png" width="45%">\
<img src="docs\image\RB03.png" width="45%"> <img src="docs\image\RB04.png" width="45%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 16MHz | FX68K（FPGA内） |
| サブCPU | 68000 166MHz | FX68K（FPGA内） |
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
 - 一部のUSBステアリングコントローラーに対応
 - RTL回路によってアーケード版の色味を再現

## サポート

| Region | Setname |
|-|-|
| Racing Beat (World) | racingb |
| Racing Beat (Japan) | racingbj |

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs\image\RB001.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
元のロムデータは改変しません。\
　　<img src="docs\image\RB002.png" width="15%">
 - 一部表示の色調補正\
アーケード版のRGB発色では見えづらかった一部のテキストなどを、確認しやすいように色調補正します。\
この機能はOSDで設定できます（デフォルト：アーケード版のまま）。\
元のロムデータは改変しません。

> [!CAUTION]
> - 通信コントローラーは未実装です。\
> Dip Switch の Network は OFF で遊んでください（デフォルトはOFF）。

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

# Power Wheels / Double Axle (1991)

<img src="docs\image\DA01.png" width="30%"> <img src="docs\image\DA02.png" width="30%"> <img src="docs\image\DA03.png" width="30%">\
<img src="docs\image\DA04.png" width="30%"> <img src="docs\image\DA05.png" width="30%"> <img src="docs\image\DA06.png" width="30%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 68000 16MHz | FX68K（FPGA内） |
| サブCPU | 68000 166MHz | FX68K（FPGA内） |
| サウンドCPU | Z80 4MHz | TV80（FPGA内） |
| サウンドチップ | YM2610 8MHz | JT10/JT12/JT49（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - DIPスイッチに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - ハイスコアの保存に対応
 - 一部のUSBステアリングコントローラーに対応
 - RTL回路によってアーケード版の色味を再現

## サポート

Power Wheels / Double Axle には、大きく２つのゲーム性を持つバリエーションが存在します。\
このコアは、どちらのバリエーションにも対応しています。

以下の２つのバージョンは、周回・制限時間・ライバルとの競走が中心のゲームです。

| Region | Setname |
|-|-|
| Power Wheels (Japan) | pwheelsj |
| Double Axle (US, linked) | dblaxleul |

<img src="docs\image\DA_PT01.png" width="35%"> <img src="docs\image\DA_PT02.png" width="35%">\
<img src="docs\image\DA_DT01.png" width="35%"> <img src="docs\image\DA_DT02.png" width="35%">

以下の３つのバージョンは、順位条件・賞金による車両強化などを備えた構成のゲームです。

| Region | Setname |
|-|-|
| Double Axle (US, Rev 1) | dblaxle |
| Double Axle (US, Rev 1, set 2) | dblaxleua |
| Double Axle (US) | dblaxleu |

<img src="docs\image\DA_DA01.png" width="35%"> <img src="docs\image\DA_DA02.png" width="35%">\
<img src="docs\image\DA_DA03.png" width="35%"> <img src="docs\image\DA_DA04.png" width="35%">

## ゲームサポート機能

 - 現在のギア（HI/LOW）の画面表示\
この機能を有効にすると、HUDのように表示されます。\
この機能はOSDで設定できます（デフォルトはOFF）。\
元のロムデータは改変しません。\
　　<img src="docs\image\DA001.png" width="15%">
 - ギアの自動変速機能\
この機能を有効にすると、現在の速度に基づいてコアが自動的にLOWギアとHIギアを切り替えます。\
この機能はOSDで設定できます（デフォルトはOFF＝手動）。\
元のロムデータは改変しません。\
　　<img src="docs\image\DA002.png" width="15%">
 - オーディオ音量調節機能\
このゲームは元々、車のエンジン音や、障害物の破壊音の音量が非常に大きいゲームです。\
この機能で、BGM・SE・ADPCMの各音量を4段階で調節できます。\
この機能はOSDで設定できます。\
元のロムデータは改変しません。

> [!CAUTION]
> - 実機振動モーター出力は未実装です。\
> Vibration関連の Dip Switch は、ゲームのフラグは立ちますが、ゲームコントローラーにはフィードバックされません（デフォルトはOFF）。
> - 通信コントローラーは未実装です。\
> 'Double Axle (US, linked)'と'Power Wheels (Japan)'では、Dip Switch の Network は OFF で遊んでください（デフォルトはOFF）。\
> ON の状態で起動すると、アーケード版の設計的に、通信コントローラーにアクセスし続けて、黒い画面で停止した状態になります。

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

　　　<!-- ******************************************************************** -->

# Ground Effects / Super Ground Effects (1992)

<img src="docs\image\GET01.png" width="45%"> <img src="docs\image\GET02.png" width="45%">

Ground Effects / Super Ground Effects は、1992年に稼働したF1をモチーフとしたアーケードのレースゲームです。\
時代がポリゴンに移行する直前、スプライト描画による3Dレースゲームとして完成された、究極のレースゲームの一本と言えるでしょう。\
また、当時F1を中継放送していたフジテレビとも提携し、日本人にはF1のテーマ曲としても名高い、T-SQUAREの名曲「TRUTH」が流れるのも特徴のひとつです。

<img src="docs\image\GEE01.png" width="30%"> <img src="docs\image\GEE02.png" width="30%"> <img src="docs\image\GEE03.png" width="30%">\
<img src="docs\image\GE01.png" width="30%"> <img src="docs\image\GE02.png" width="30%"> <img src="docs\image\GE03.png" width="30%">\
<img src="docs\image\GE04.png" width="30%"> <img src="docs\image\GE05.png" width="30%"> <img src="docs\image\GE06.png" width="30%">

| 集積回路 | プロセッサ | 内部処理 |
|-|-|-|
| メインCPU | 	68EC020 / 20MHz STEP基準 | TG68KdotC / 68020モード（FPGA内） |
| サウンドCPU | 68000 / 16MHz STEP基準 | TG68KdotC/ 68000モード（FPGA内） |
| サウンドチップ | ES5505 / 16MHz | 	独自OTIS RTL（FPGA内） |
| サウンドDSP | ES5510 / 106MHz | 		独自ESP RTL（FPGA内） |

- 道路、スプライト、背景、画面レイアウトは、FPGA内部のRTL回路によって処理されます。
- MAMEのソースコードやレンダリングロジックは使用していません。

## 機能

 - サービスモードに対応
 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - アナログコントローラーに対応
 - Cyber Stickに対応
 - ハイスコアの保存に対応
 - 一部のUSBステアリングコントローラーに対応
 - RTL回路によってアーケード版の色味を再現

## サポート

| Region | Setname |
|-|-|
| Ground Effects (Japan) | groundfx |

- Ground Effects と Super Ground Effects の違いは、筐体の差によるもので、ゲーム性自体に大きな変更はありません。
サービスモードから切り替えることができます。

> [!CAUTION]
> - このコアは、MiSTerFPGAのSDRAMが128MB必要です。128MB未満の場合は起動しません。\
> また、メモリの展開のため、起動時に長めのLoading時間がかかります。
> - 通信コントローラーは未実装です。\
> ON の状態で起動しても、接続せずにシングルプレイとして起動するため、プレイには支障ありません。

> [!NOTE]
> 推奨するプレイ方法
> - CRTモニターでプレイする際に、ガンマ補正を0.80、コントラスト補正を1.10に設定すると、オリジナルのアーケード筐体でプレイしているような体験を再現できます！
> - ぜひステアリングコントローラーで遊んでください！

　　　<!-- ******************************************************************** -->

　　　<!-- ******************************************************************** -->

# Let's! TV Play Classic (2006)

バンダイの「レッツ！TVプレイCLASSIC」は、2006年に日本国内で発売されたテレビ接続型のプラグ＆プレイゲーム機です。\
各タイトルいずれも、アーケード版を元にして丁寧な独自の移植がされており、アーケード版やファミコン版などとも一味違うゲームプレイを楽しむことができます。

<img src="docs\image\LTP001.png" width="40%">

## ラインナップ（全4機種）

### ナムコ ノスタルジア 1

  - ゼビウス
  - マッピー
  - ゼビウス スクランブルミッション（リミックス）
  - マッピー ニャームコ団の逆襲（リミックス）

<img src="docs\image\LTP_N101.png" width="40%"> <img src="docs\image\LTP_N102.png" width="40%">

<img src="docs\image\LTP_N1T1_01.png" width="20%"> <img src="docs\image\LTP_N1T1_02.png" width="20%"> <img src="docs\image\LTP_N1T2_01.png" width="20%"> <img src="docs\image\LTP_N1T2_02.png" width="20%">
<img src="docs\image\LTP_N1T3_01.png" width="20%"> <img src="docs\image\LTP_N1T3_02.png" width="20%"> <img src="docs\image\LTP_N1T4_01.png" width="20%"> <img src="docs\image\LTP_N1T4_02.png" width="20%">

### ナムコ ノスタルジア 2

  - ドラゴンバスター
  - ギャプラス
  - ドラゴンバスター ハンドレッド（リミックス）
  - ギャプラス ファランクス（リミックス）

<img src="docs\image\LTP_N201.png" width="40%"> <img src="docs\image\LTP_N202.png" width="40%">

<img src="docs\image\LTP_N2T1_01.png" width="20%"> <img src="docs\image\LTP_N2T1_02.png" width="20%"> <img src="docs\image\LTP_N2T2_01.png" width="20%"> <img src="docs\image\LTP_N2T2_02.png" width="20%">
<img src="docs\image\LTP_N2T3_01.png" width="20%"> <img src="docs\image\LTP_N2T3_02.png" width="20%"> <img src="docs\image\LTP_N2T4_01.png" width="20%"> <img src="docs\image\LTP_N2T4_02.png" width="20%">

### タイトー ノスタルジア 1

  - 影の伝説
  - 黄金の城
  - 影の伝説 改伝（リミックス）
  - 黄金の城 アマゾネス（リミックス）

<img src="docs\image\LTP_T101.png" width="40%"> <img src="docs\image\LTP_T102.png" width="40%">

<img src="docs\image\LTP_T1T1_01.png" width="20%"> <img src="docs\image\LTP_T1T1_02.png" width="20%"> <img src="docs\image\LTP_T1T2_01.png" width="20%"> <img src="docs\image\LTP_T1T2_02.png" width="20%">
<img src="docs\image\LTP_T1T3_01.png" width="20%"> <img src="docs\image\LTP_T1T3_02.png" width="20%"> <img src="docs\image\LTP_T1T4_01.png" width="20%"> <img src="docs\image\LTP_T1T4_02.png" width="20%">

### タイトー ノスタルジア 2

  - 奇々怪界
  - スラップファイト
  - 奇々怪界 覚蓮坊（リミックス）
  - スラップファイト タイガー（リミックス）

<img src="docs\image\LTP_T201.png" width="40%"> <img src="docs\image\LTP_T202.png" width="40%">

<img src="docs\image\LTP_T2T1_01.png" width="20%"> <img src="docs\image\LTP_T2T1_02.png" width="20%"> <img src="docs\image\LTP_T2T2_01.png" width="20%"> <img src="docs\image\LTP_T2T2_02.png" width="20%">
<img src="docs\image\LTP_T2T3_01.png" width="20%"> <img src="docs\image\LTP_T2T3_02.png" width="20%"> <img src="docs\image\LTP_T2T4_01.png" width="20%"> <img src="docs\image\LTP_T2T4_02.png" width="20%">

## 機能

 - CRTモニター出力に対応し、水平/垂直の位置調整が可能
 - ガンマ補正とコントラスト補正に対応
 - データ保存に対応

## インストールと実行方法

- ダウンロードした`LetsTVClassic.rbf`を`/media/fat/_Console`にコピーしてください。
- `/media/fat/games`に`LetsTVClassic`フォルダを作り、ロムイメージをコピーしてください。
- コアを起動したら、OSDの Load ROM からロムイメージを選択してください。ゲームが始まります。
- ロムイメージはMAMEのものが使用できます。

## サポート

| Title | Setname |
|-|-|
| ナムコ ノスタルジア 1 | namcons1 |
| ナムコ ノスタルジア 2 | namcons2 |
| タイトー ノスタルジア 1 | taitons1 |
| タイトー ノスタルジア 2 | taitons2 |
