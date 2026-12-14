**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | Polski | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](pl-CONTRIBUTING) · [العربية](pl-CONTRIBUTING) · [Čeština](pl-CONTRIBUTING) · [Deutsch](pl-CONTRIBUTING) · [Español](pl-CONTRIBUTING) · [فارسی](pl-CONTRIBUTING) · [Français](pl-CONTRIBUTING) · [हिन्दी](pl-CONTRIBUTING) · [Bahasa Indonesia](pl-CONTRIBUTING) · [Italiano](pl-CONTRIBUTING) · [日本語](pl-CONTRIBUTING) · [한국어](pl-CONTRIBUTING) · [Nederlands](pl-CONTRIBUTING) · Polski · [Português](pl-CONTRIBUTING) · [Русский](pl-CONTRIBUTING) · [Svenska](pl-CONTRIBUTING) · [ไทย](pl-CONTRIBUTING) · [Türkçe](pl-CONTRIBUTING) · [Українська](pl-CONTRIBUTING) · [Tiếng Việt](pl-CONTRIBUTING) · [中文](pl-CONTRIBUTING)

---

# Współtworzenie

Dziękujemy za zainteresowanie VD Google. Wkład jest mile widziany: tłumaczenia, zgłoszenia
błędów, dokumentacja i kod.

## Zasady podstawowe

- **VD Google czyta prawdę i nigdy niczego nie fałszuje.** Wkład musi to zachować.
  Prawdziwy wynik negatywny pozostaje negatywny, nieaktualna pamięć podręczna jest
  oznaczana jako zbuforowana, brakująca wartość to Nieznane. Nie łagodź odczytu, by
  wyglądał ładniej.
- **Prywatność jest absolutna.** Aplikacja nie deklaruje żadnych uprawnień, a WebUI nie
  kontaktuje się z żadnym zdalnym źródłem. Nigdy nie dodawaj uprawnienia, wywołania
  sieciowego ani niczego, co wysyła dane poza urządzenie.
- **Aplikacja i WebUI są identyczne.** Każda zmiana tego, co jest pokazywane, lub
  eksportowanego raportu musi trafić do obu, z tym samym sformułowaniem. Nigdy nie mogą
  się rozjechać.
- **Etykiety żyją raz, w 21 językach.** Każdy tekst widoczny dla użytkownika jest
  zdefiniowany dla aplikacji (`res/values*/strings.xml`) i dla WebUI (`webroot/lang/`).
  Jeśli dodajesz lub zmieniasz etykietę, zaktualizuj wszystkie języki.

## Tłumaczenia

Tłumaczenia to najłatwiejszy i najcenniejszy wkład. Readme jest tłumaczone na język
(`README.<lang>.md`), teksty aplikacji i WebUI na język, a ta dokumentacja pod
`docs/<lang>/`. Zachowuj spójność terminologii w obrębie języka, dopasuj się do
istniejącego tonu i nigdy nie tłumacz maszynowo terminu technicznego, którego nie jesteś
pewien.

## Zgłaszanie błędu

Otwórz zgłoszenie z modelem swojego urządzenia, wersją Androida oraz (jeśli dotyczy
odczytu) **eksportem** (nie zawiera żadnych danych osobowych). Sekcja diagnostyczna
eksportu jest stworzona dokładnie do tego.

## Kod

- Buduj release, nigdy debug. Testuj na prawdziwym, zrootowanym urządzeniu.
- Nie umieszczaj komentarzy w kodzie, nazwy wyjaśniają intencję. Jedynym nagłówkiem jest
  baner licencyjny na górze każdego pliku źródłowego.
- Dopasuj się do istniejącego stylu i utrzymuj zmiany w jednym temacie.

## Licencja

Współtworząc, zgadzasz się, że twój wkład jest licencjonowany na warunkach projektowej
**GNU AGPL-3.0-or-later**.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
