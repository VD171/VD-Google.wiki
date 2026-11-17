**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | Deutsch | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Sicherheitsrichtlinie

VD Google ist ein Datenschutzwerkzeug. Es läuft als Root und liest sensiblen Zustand, daher werden
Sicherheitsmeldungen ernst genommen.

## Eine Schwachstelle melden

Bitte melde Sicherheitsprobleme **privat**, nicht in einem öffentlichen Issue:

- E-Mail an **vd.priv8@pm.me**.
- Beschreibe das Problem, die betroffene Version und wie man es reproduziert.
- Wenn es um eine Datenoffenlegung geht, beschreibe die Problemklasse; du musst keinen funktionierenden
  Exploit anhängen.

Du erhältst so schnell wie möglich eine Antwort. Bitte gib ein angemessenes Zeitfenster, um das
Problem zu beheben, bevor eine öffentliche Offenlegung erfolgt.

## Was als Sicherheitsproblem zählt

Wegen dem, was VD Google verspricht, sind diese besonders wichtig:

- Alles, was die App dazu bringen würde, das Netzwerk zu erreichen oder irgendwelche Daten vom Gerät
  zu senden.
- Alles, was persönliche Daten in einen **Export** durchsickern ließe (eine Telefonnummer,
  Anmeldedaten, Nachrichteninhalte, einen Kontaktnamen oder einen pro-Identität-Fingerabdruck).
- Alles, was die eine bereinigende Aktion den Zustand ändern lässt, ohne Bestätigung oder ohne
  protokolliert zu werden.

## Was kein Sicherheitsproblem ist

- Eine Lesung, die "falsch" aussieht, aber die ehrliche Wahrheit ist (zum Beispiel
  mobilfunkanbieterseitige RCS-Zeilen, die Nein anzeigen, während RCS über Googles Backend läuft).
  Siehe die [Bedienungsanleitung](de-USER-GUIDE).
- Das Fehlen eines Play-Integrity-Urteils. Dieses Urteil liegt nicht auf dem Gerät, und VD Google
  wird es nicht erfinden.

## Unterstützte Versionen

Nur die zuletzt veröffentlichte Version wird unterstützt. Bitte reproduziere auf dem neuesten Build,
bevor du meldest.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen; siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
