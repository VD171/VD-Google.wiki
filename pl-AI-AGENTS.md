**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | Polski | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](pl-AI-AGENTS) · [العربية](pl-AI-AGENTS) · [Čeština](pl-AI-AGENTS) · [Deutsch](pl-AI-AGENTS) · [Español](pl-AI-AGENTS) · [فارسی](pl-AI-AGENTS) · [Français](pl-AI-AGENTS) · [हिन्दी](pl-AI-AGENTS) · [Bahasa Indonesia](pl-AI-AGENTS) · [Italiano](pl-AI-AGENTS) · [日本語](pl-AI-AGENTS) · [한국어](pl-AI-AGENTS) · [Nederlands](pl-AI-AGENTS) · Polski · [Português](pl-AI-AGENTS) · [Русский](pl-AI-AGENTS) · [Svenska](pl-AI-AGENTS) · [ไทย](pl-AI-AGENTS) · [Türkçe](pl-AI-AGENTS) · [Українська](pl-AI-AGENTS) · [Tiếng Việt](pl-AI-AGENTS) · [中文](pl-AI-AGENTS)

---

# Agenci AI

VD Google zamienia własne zapisy Google na urządzeniu w coś, co **agent AI może odczytać w jednym kroku**. Zamiast otwierać kilka aplikacji i baz danych Google i zgadywać ich znaczenie, agent czyta jeden ustrukturyzowany **eksport** i wie dokładnie, co urządzenie zgłasza na temat RCS, Google Wallet i Play Integrity.

Ta strona rozwija pomysł przedstawiony w README.

## Eksport

Zarówno aplikacja, jak i WebUI tworzą ten sam eksport JSON:

- **Aplikacja**: akcja **Eksportuj** udostępnia lub zapisuje raport.
- **WebUI**: akcja **Eksportuj** zapisuje go w `/sdcard/Download/VDGoogle/vdgoogle-<timestamp>.json`.

Oba mają ten sam schemat, ponieważ aplikacja i WebUI są utrzymywane jako identyczne. Nic nie jest nigdzie wysyłane: eksport jest zapisywany na urządzeniu i tam pozostaje.

## Co się w nim znajduje

Eksport to jeden obiekt JSON z następującymi kluczami najwyższego poziomu:

- `app`, `surface`, `schemaVersion`, `version`, `exportedAt`, `timezone` - co utworzyło raport, z jakiego interfejsu (aplikacja lub WebUI), wersję schematu i kiedy, w oznaczonej strefie czasowej urządzenia.
- `rcsConnected`, `walletAttested`, `paymentAllowlisted` - główne werdykty jako zwykłe true lub false albo null, gdy urządzenie nie udziela odpowiedzi, dzięki czemu agent odczytuje odpowiedź bez wyprowadzania jej ze szczegółów poniżej.
- `device` - producent, model, wersja Androida i poziom SDK.
- `rcs` - dostępność, stan, wersja konfiguracji, zgodne kontakty, autoryzacja operatora, obecność (UCE) i powiązane znaczniki czasu.
- `wallet` - która aplikacja płatnicza jest zainstalowana (Google Wallet i Google Pay), atestacja płatności, podsumowanie listy dozwolonych płatności (ile aplikacji, które poprosiły Google o werdykt płatności na tym urządzeniu, zostało dopuszczonych), sprzęt NFC, stan płatności zbliżeniowych, akceptacja blokady ekranu oraz czy kiedykolwiek dodano kartę.
- `diagnostics` - sekcja autodiagnostyki, stworzona do zgłoszeń błędów.

Eksport nie zawiera **żadnych danych osobowych**: żadnego numeru telefonu, żadnych poświadczeń, żadnej treści wiadomości, żadnej nazwy kontaktu. Każda wartość to uczciwy odczyt, prawdziwe nie pozostaje nie, nieaktualna pamięć podręczna jest oznaczana jako z pamięci podręcznej, brakująca wartość to Nieznane.

## Tylko do odczytu, z jedną rejestrowaną akcją

VD Google czyta. Jedynym wyjątkiem jest akcja sanityzacji (wyczyszczenie zapisanego w pamięci podręcznej wyniku atestacji Google Wallet, aby wymusić ponowne sprawdzenie). Każda akcja zmieniająca stan prosi o potwierdzenie na urządzeniu i jest zapisywana w lokalnym dzienniku akcji w formacie JSON. Agent sterujący WebUI widzi to samo potwierdzenie i ten sam dziennik, nie ma ukrytej, nierejestrowanej ścieżki.

## Plik, a nie usługa sieciowa

VD Google nie udostępnia żadnego API sieciowego ani gniazda dla twoich danych: aplikacja nie deklaruje żadnych uprawnień, a WebUI łączy się z siecią tylko po to, by pobrać własne podpisane aktualizacje. Agent korzysta z **pliku eksportu**, nie wywołuje usługi. To jest gwarancja prywatności, zachowana nawet przy automatyzacji.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
