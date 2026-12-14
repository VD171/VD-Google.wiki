**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | 日本語 | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

<!--
  ======================================================================
   VD GOOGLE  ::  your Google services, read on-device
   RCS, Google Wallet and Play Integrity attestations, read on-device via root.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Google
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Google.4803837/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](ja-CONTRIBUTING) · [العربية](ja-CONTRIBUTING) · [Čeština](ja-CONTRIBUTING) · [Deutsch](ja-CONTRIBUTING) · [Español](ja-CONTRIBUTING) · [فارسی](ja-CONTRIBUTING) · [Français](ja-CONTRIBUTING) · [हिन्दी](ja-CONTRIBUTING) · [Bahasa Indonesia](ja-CONTRIBUTING) · [Italiano](ja-CONTRIBUTING) · 日本語 · [한국어](ja-CONTRIBUTING) · [Nederlands](ja-CONTRIBUTING) · [Polski](ja-CONTRIBUTING) · [Português](ja-CONTRIBUTING) · [Русский](ja-CONTRIBUTING) · [Svenska](ja-CONTRIBUTING) · [ไทย](ja-CONTRIBUTING) · [Türkçe](ja-CONTRIBUTING) · [Українська](ja-CONTRIBUTING) · [Tiếng Việt](ja-CONTRIBUTING) · [中文](ja-CONTRIBUTING)

---

# 貢献する

VD Google にご興味をお持ちいただきありがとうございます。貢献を歓迎します: 翻訳、バグ報告、
ドキュメント、コード。

## 基本ルール

- **VD Google は真実を読み、決して何も偽らない。** 貢献はそれを保たなければなりません。
  本当の否定は否定のままであり、古いキャッシュはキャッシュと表示され、欠けている値は不明
  です。見栄えを良くするために読み取りを和らげないでください。
- **プライバシーは絶対である。** アプリは一切の権限を宣言せず、WebUI はいかなるリモート
  オリジンにも接続しません。権限、ネットワーク呼び出し、またはデバイスの外へデータを送る
  ものを決して追加しないでください。
- **アプリと WebUI は同一である。** 表示されるもの、またはエクスポートされるレポートへの
  いかなる変更も、同じ文言で両方に反映されなければなりません。両者は決して乖離してはなりません。
- **ラベルは 21 言語で一度だけ存在する。** ユーザーに表示されるすべての文字列は、アプリ
  （`res/values*/strings.xml`）と WebUI（`webroot/lang/`）向けに定義されています。ラベルを
  追加または変更する場合は、すべての言語を更新してください。

## 翻訳

翻訳は最も簡単で、最も価値のある貢献です。readme は言語ごとに（`README.<lang>.md`）、
アプリと WebUI の文字列は言語ごとに、そしてこのドキュメントは `docs/<lang>/` 以下で翻訳
されます。一つの言語の中で用語を一貫させ、既存のトーンに合わせ、確信のない技術用語を決して
機械翻訳しないでください。

## バグを報告する

デバイスのモデル、Android のバージョン、そして（読み取りに関するものであれば）
**エクスポート**（個人データは含まれません）を添えて issue を開いてください。エクスポートの
診断セクションはまさにこのために作られています。

## コード

- release でビルドし、決して debug ではビルドしない。実際の root 化されたデバイスでテストする。
- コードの中にコメントを置かない。名前が意図を説明する。唯一のヘッダーは各ソースファイルの
  先頭にあるライセンスバナーです。
- 既存のスタイルに合わせ、変更を焦点を絞ったものに保つ。

## ライセンス

貢献することで、あなたは自分の貢献がプロジェクトの **GNU AGPL-3.0-or-later** の下で
ライセンスされることに同意します。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
