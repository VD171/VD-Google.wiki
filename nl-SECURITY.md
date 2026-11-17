**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | Nederlands | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Beveiligingsbeleid

VD Google is een privacytool. Ze draait als root en leest gevoelige status, dus
beveiligingsmeldingen worden serieus genomen.

## Een kwetsbaarheid melden

Meld beveiligingsproblemen alsjeblieft **privaat**, niet in een openbare issue:

- E-mail **vd.priv8@pm.me**.
- Beschrijf het probleem, de getroffen versie, en hoe je het reproduceert.
- Als het om gegevensblootstelling gaat, beschrijf de klasse van het probleem; je hoeft geen
  werkende exploit mee te sturen.

Je krijgt zo snel mogelijk een reactie. Geef alsjeblieft een redelijk venster om het
probleem op te lossen voordat er iets openbaar wordt gemaakt.

## Wat telt als een beveiligingsprobleem

Vanwege wat VD Google belooft, zijn deze bijzonder belangrijk:

- Alles wat de app het netwerk zou laten bereiken, of enige gegevens van het toestel zou
  laten versturen.
- Alles wat persoonlijke gegevens zou laten lekken in een **export** (een telefoonnummer,
  inloggegevens, berichtinhoud, contactnaam, of een per-identiteit-vingerafdruk).
- Alles wat de enige opschonende actie de status laat wijzigen zonder bevestiging of zonder
  gelogd te worden.

## Wat geen beveiligingsprobleem is

- Een aflezing die er "verkeerd" uitziet maar de eerlijke waarheid is (bijvoorbeeld
  provider-zijde RCS-regels die No lezen terwijl RCS op Googles backend draait). Zie de
  [gebruikershandleiding](nl-USER-GUIDE).
- De afwezigheid van een Play Integrity-oordeel. Dat oordeel staat niet op het toestel en VD
  Google zal het niet verzinnen.

## Ondersteunde versies

Alleen de laatst uitgebrachte versie wordt ondersteund. Reproduceer alsjeblieft op de
nieuwste build voordat je meldt.

<!-- doc-footer -->

---

> _Deze documentatie is gegenereerd met Claude (Anthropic) en wordt onderhouden door VD171. Correcties en verbeteringen zijn welkom; zie [CONTRIBUTING.md](nl-CONTRIBUTING)._
