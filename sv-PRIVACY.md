**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | Svenska | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](sv-PRIVACY) · [العربية](sv-PRIVACY) · [Čeština](sv-PRIVACY) · [Deutsch](sv-PRIVACY) · [Español](sv-PRIVACY) · [فارسی](sv-PRIVACY) · [Français](sv-PRIVACY) · [हिन्दी](sv-PRIVACY) · [Bahasa Indonesia](sv-PRIVACY) · [Italiano](sv-PRIVACY) · [日本語](sv-PRIVACY) · [한국어](sv-PRIVACY) · [Nederlands](sv-PRIVACY) · [Polski](sv-PRIVACY) · [Português](sv-PRIVACY) · [Русский](sv-PRIVACY) · Svenska · [ไทย](sv-PRIVACY) · [Türkçe](sv-PRIVACY) · [Українська](sv-PRIVACY) · [Tiếng Việt](sv-PRIVACY) · [中文](sv-PRIVACY)

---

# Integritet

Integritet är inte en funktion i VD Google: det är hela poängen. Den här sidan anger exakt
vad appen gör och inte gör med dina data, i klara ordalag som du kan verifiera.

## Löftet

- **Ingen internetbehörighet ges.** Appens manifest deklarerar inga behörigheter alls:
  inte internet, inte lagring, inte kontakter, ingenting. Det finns inget att tillåta.
- **Ingenting du läser lagras, skickas eller överförs** utanför din enhet. WebUI-modulen kan hämta sina egna signerade uppdateringar, men skickar inget om dig.
- Varje läsning sker **lokalt, via root**, och stannar på enheten.

## Varför det behöver root i stället för behörigheter

Tillståndet för RCS, Wallet och attestering som VD Google förklarar lever i skyddade,
endast system-åtkomliga områden av Android som vanliga appar inte kan se. VD Google läser
dem med root i stället för att be dig om breda behörigheter. Root är den smala, granskbara
vägen in, en hög med körtidsbehörigheter skulle vara den breda, läckande vägen. Appen
väljer den smala.

## Exporten saneras

När du exporterar en rapport sanerar VD Google den innan den skrivs:

- **Aldrig inkluderat:** ditt telefonnummer, någon autentiseringsuppgift, cookie eller
  token, meddelandeinnehåll, kontaktnamn eller råa kapacitetsblobbar.
- **Redigerat bort:** långa sifferföljder och värden som ser ut som hemligheter ersätts
  med en platshållare.
- **Diagnostik** bär endast struktur (schemanamn, antal, storlekar, versioner). Varje
  per-identitet-fingeravtryck som råkar förekomma inuti ett namn kollapsas bort.

Rapporten är din. Den skrivs där du väljer, delas endast om du delar den, och innehåller
inget som identifierar dig.

## Åtgärder är uttryckliga och loggade

VD Google kan rensa Google Wallets cachade attesteringsresultat så att en framtida
omkontroll startar på nytt. Varje åtgärd som ändrar tillstånd:

1. ber dig bekräfta först, och
2. skrivs till en lokal JSON-logg på enheten.

Ingen sådan åtgärd når någonsin nätverket, och ingenting den gör lämnar din telefon.

## Verifiera själv

Du behöver inte ta något av detta på tro:

- Källkoden är offentlig: <https://github.com/VD171/VD-Google>.
- Manifestet finns i källkoden, bekräfta att det inte deklarerar några behörigheter.
- WebUI:ns Content-Security-Policy finns i källkoden, bekräfta att den bara tillåter uppdateringsflödets källa och blockerar alla andra.
- De medföljande binärerna är dokumenterade med kontrollsummor i
  [Medföljande binärer](sv-BINARIES).

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
