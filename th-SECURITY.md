**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | ไทย | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](th-SECURITY) · [العربية](th-SECURITY) · [Čeština](th-SECURITY) · [Deutsch](th-SECURITY) · [Español](th-SECURITY) · [فارسی](th-SECURITY) · [Français](th-SECURITY) · [हिन्दी](th-SECURITY) · [Bahasa Indonesia](th-SECURITY) · [Italiano](th-SECURITY) · [日本語](th-SECURITY) · [한국어](th-SECURITY) · [Nederlands](th-SECURITY) · [Polski](th-SECURITY) · [Português](th-SECURITY) · [Русский](th-SECURITY) · [Svenska](th-SECURITY) · ไทย · [Türkçe](th-SECURITY) · [Українська](th-SECURITY) · [Tiếng Việt](th-SECURITY) · [中文](th-SECURITY)

---

# นโยบายความปลอดภัย

VD Google เป็นเครื่องมือด้านความเป็นส่วนตัว มันทำงานในฐานะ root และอ่านสถานะที่ละเอียดอ่อน
ดังนั้นรายงานด้านความปลอดภัยจึงได้รับการพิจารณาอย่างจริงจัง

## การรายงานช่องโหว่

โปรดรายงานปัญหาด้านความปลอดภัย **เป็นการส่วนตัว** ไม่ใช่ใน issue สาธารณะ:

- อีเมล **vd.priv8@pm.me**
- อธิบายปัญหา เวอร์ชันที่ได้รับผลกระทบ และวิธีการทำซ้ำ
- หากเกี่ยวข้องกับการเปิดเผยข้อมูล ให้อธิบายประเภทของปัญหา คุณไม่จำเป็นต้องแนบ exploit ที่
  ใช้งานได้จริง

คุณจะได้รับการตอบกลับโดยเร็วที่สุด โปรดให้ระยะเวลาที่สมเหตุสมผลในการแก้ไขปัญหาก่อนการเปิดเผย
ต่อสาธารณะใด ๆ

## อะไรนับเป็นปัญหาด้านความปลอดภัย

เนื่องด้วยสิ่งที่ VD Google สัญญาไว้ สิ่งเหล่านี้จึงสำคัญเป็นพิเศษ:

- สิ่งใดก็ตามที่จะทำให้แอปเข้าถึงเครือข่าย หรือส่งข้อมูลใด ๆ ออกจากอุปกรณ์
- สิ่งใดก็ตามที่จะทำให้ข้อมูลส่วนบุคคลรั่วไหลเข้าไปใน **export** (หมายเลขโทรศัพท์ ข้อมูลรับรอง
  เนื้อหาข้อความ ชื่อผู้ติดต่อ หรือลายนิ้วมือต่อตัวตน)
- สิ่งใดก็ตามที่ทำให้การกระทำล้างข้อมูลเพียงอย่างเดียวนั้นเปลี่ยนสถานะได้โดยไม่ต้องยืนยัน หรือ
  โดยไม่ถูกบันทึก

## อะไรไม่ใช่ปัญหาด้านความปลอดภัย

- ผลการอ่านที่ดู "ผิด" แต่เป็นความจริงที่ซื่อตรง (ตัวอย่างเช่น บรรทัด RCS ฝั่งผู้ให้บริการอ่าน
  เป็น No ในขณะที่ RCS ทำงานบนแบ็กเอนด์ของ Google) ดู[คู่มือผู้ใช้](th-USER-GUIDE)
- การไม่มีคำตัดสิน Play Integrity คำตัดสินนั้นไม่ได้อยู่บนอุปกรณ์ และ VD Google จะไม่กุมันขึ้นมา

## เวอร์ชันที่รองรับ

รองรับเฉพาะเวอร์ชันล่าสุดที่ปล่อยออกมาเท่านั้น โปรดทำซ้ำบนบิลด์ล่าสุดก่อนรายงาน

<!-- doc-footer -->

---

> _เอกสารนี้สร้างขึ้นด้วย Claude (Anthropic) และดูแลโดย VD171 ยินดีรับการแก้ไขและการปรับปรุง ดู [CONTRIBUTING.md](th-CONTRIBUTING)_
