# Choro Pad — Xiaomi Pad 6S Pro Triple Boot

HyperOS / Windows 11 / macOS 27.3 triple boot for Xiaomi Pad 6S Pro 12.4 (sheng, 12GB/512GB).

## Status
V0.8.2 — triple boot and on-device round-trip working. Boot menu background is now native 3048x2032 (palette-compressed to fit the firmware volume), and both boot paths show a Choro Lab boot logo.
Not yet a turnkey installer. Code cleanup and stability checks are in progress toward V1.0.0.

## What works
- Power-on boot menu: HyperOS / Windows 11 / macOS / Fastboot
- Countdown only on the top item; volume keys stop it
- macOS (UniXNU) menu can return to the ChoroPad Boot Menu on-device, no PC needed
- Slot A/B switching via GPT attributes + UFS bBootLunEn, cold reset
- Native-resolution boot menu background (3048x2032, 256-color palette)
- Choro Lab boot logo on both slot A and slot B UEFI paths

## Layout
- HyperOS 144GiB / Windows 144GiB / macOS 144GiB / ESP 1GiB / shared exFAT 32GiB
- GPT expanded from 32 to 128 entries

## Credits / upstream
Built on UniXNU, the Project Aloha / Windows-on-ARM ecosystem (woa-msmnile / DuoWoA), and the sheng UEFI work. Thanks to all upstream authors.
Official UniXNU: https://unixnu.com

## Disclaimer
Experimental, personal build. Not affiliated with Xiaomi, Microsoft, or Apple.
Releases will be published here when ready.

---

# Choro Pad — Xiaomi Pad 6S Pro トリプルブート

Xiaomi Pad 6S Pro 12.4（sheng / 12GB・512GB）で HyperOS / Windows 11 / macOS 27.3 を切り替えるトリプルブート構成。

## 状態
V0.8.2 — トリプルブートと端末単体での往復が動作しています。ブートメニュー背景はネイティブ3048x2032（ファームウェア容量に収めるため256色パレット化）になり、A/B両スロットの起動ロゴ画面にChoro Labロゴを表示します。
まだワンタッチで導入できるインストーラーではありません。V1.0.0に向けてコード整理と安定確認を進めています。

## 動くもの
- 電源オンでブートメニュー: HyperOS / Windows 11 / macOS / Fastboot
- カウントダウンは最上段のみ、音量ボタンで停止
- macOS（UniXNU）メニューからChoroPad Boot Menuへ端末単体で復帰可能（PC不要）
- GPT属性＋UFS bBootLunEnによるスロットA/B切替、cold reset
- ネイティブ解像度のブートメニュー背景（3048x2032、256色パレット）
- A/B両スロットのUEFI起動ロゴ画面にChoro Labロゴ

## 容量配分
- HyperOS 144GiB / Windows 144GiB / macOS 144GiB / ESP 1GiB / 共有exFAT 32GiB
- GPTは32枠から128枠へ拡張済み

## クレジット / 上流
UniXNU、Project Aloha / Windows-on-ARM 系（woa-msmnile / DuoWoA）、sheng向けUEFIの成果の上に成り立っています。上流の作者の皆さんに感謝します。
UniXNU公式: https://unixnu.com

## 注意
実験的な個人ビルドです。Xiaomi / Microsoft / Apple とは無関係です。
配布物は準備ができ次第ここで公開します。




![Choro Pad boot menu](https://github.com/user-attachments/assets/4b3bde36-3f2a-4c0e-86a8-5c9d21a3f0b1)
