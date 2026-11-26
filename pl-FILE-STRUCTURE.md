**Languages:** [English](FILE-STRUCTURE) | [العربية](ar-FILE-STRUCTURE) | [Čeština](cs-FILE-STRUCTURE) | [Deutsch](de-FILE-STRUCTURE) | [Español](es-FILE-STRUCTURE) | [فارسی](fa-FILE-STRUCTURE) | [Français](fr-FILE-STRUCTURE) | [हिन्दी](hi-FILE-STRUCTURE) | [Bahasa Indonesia](id-FILE-STRUCTURE) | [Italiano](it-FILE-STRUCTURE) | [日本語](ja-FILE-STRUCTURE) | [한국어](ko-FILE-STRUCTURE) | [Nederlands](nl-FILE-STRUCTURE) | Polski | [Português](pt-FILE-STRUCTURE) | [Русский](ru-FILE-STRUCTURE) | [Svenska](sv-FILE-STRUCTURE) | [ไทย](th-FILE-STRUCTURE) | [Türkçe](tr-FILE-STRUCTURE) | [Українська](uk-FILE-STRUCTURE) | [Tiếng Việt](vi-FILE-STRUCTURE) | [中文](zh-FILE-STRUCTURE)

---

# Struktura plików

Jak rozłożone jest repozytorium VD Google, abyś mógł się odnaleźć w kodzie źródłowym.

```
VD-Google/
├── README.md, README.<lang>.md       # the readme, in 21 languages
├── LICENSE                           # GNU AGPL-3.0-or-later
├── CHANGELOG.md                      # user-facing release notes
├── images/                           # screenshots used by the readme
├── docs/                             # this documentation (source of the wiki)
│   ├── USER-GUIDE.md, ARCHITECTURE.md, PRIVACY.md, BINARIES.md, FILE-STRUCTURE.md
│   └── <lang>/                       # the same docs in each language
├── tools/                            # maintenance scripts (wiki, docs nav)
├── .github/                          # CI and the wiki-sync workflow
│   ├── workflows/
│   └── scripts/gen_wiki.sh
└── VDGoogle/                         # the Gradle project
    ├── app/                          # the Android app
    │   └── src/main/
    │       ├── java/ru/vd171/vdgoogle/
    │       │   ├── data/             # the readers and their data models
    │       │   ├── ui/               # Compose screens and view model
    │       │   ├── root/             # the libsu RootService bridge
    │       │   └── util/             # export, formatting, action log
    │       ├── res/                  # layouts and the 21-language strings
    │       └── assets/bin/           # the bundled sqlite3 (see BINARIES.md)
    └── webui/                        # the WebUI module
        ├── module.prop, customize.sh, update.json
        ├── bin/                      # the bundled sqlite3, per ABI
        └── webroot/                  # the HTML/JS/CSS WebUI
            ├── index.html, scripts.js
            └── lang/                 # the 21-language strings for the WebUI
```

## Gdzie co żyje

- **Czytniki**: co VD Google czyta i jak to czyta, żyją wyłącznie w
  `VDGoogle/app/src/main/java/ru/vd171/vdgoogle/data/` (aplikacja) i
  `VDGoogle/webui/webroot/scripts.js` (WebUI). Oba odzwierciedlają się nawzajem dokładnie.
- **Teksty** są jedynym źródłem każdej etykiety, w 21 językach: aplikacja pod
  `res/values*/strings.xml`, WebUI pod `webroot/lang/`. Etykieta nigdy nie jest pisana
  dwa razy.
- **Dokumentacja** żyje w `docs/`. Jest źródłem prawdy dla wiki projektu, wiki jest z niej
  generowane (zobacz `tools/` i `.github/scripts/gen_wiki.sh`).
- **Wbudowane narzędzie** (`sqlite3`) żyje w `assets/bin/` dla aplikacji i `bin/` dla
  modułu, i jest udokumentowane w [Wbudowane pliki binarne](pl-BINARIES).

## Wynik kompilacji

Kompilacje release produkują APK i ZIP WebUI. Artefakty kompilacji nie są commitowane.
Zobacz readme, aby dowiedzieć się, jak budować.

## Stan czasu wykonania

Na urządzeniu moduł WebUI przechowuje swój stan pod `/data/adb/vdgoogle/`:

- `scratch/`: krótkotrwałe kopie bazy danych, brane na bok, aby zapytanie nigdy nie
  dotykało żywego pliku. Każdy odczyt usuwa swoje własne kopie, a wszelkie pozostałości po
  przerwanym uruchomieniu są czyszczone przy następnym otwarciu WebUI. Nic tutaj nie jest
  przechowywane.
- `actions.jsonl`: lokalny log działań zmieniających stan (wyczyszczenie pamięci
  podręcznej Google Wallet), po jednej linii JSON każde, ograniczony do ostatnich 200
  wpisów. Nigdy nie opuszcza urządzenia.

Aplikacja przechowuje te same krótkotrwałe kopie scratch we własnej prywatnej pamięci
podręcznej, a swój log działań zapisuje wewnątrz własnego prywatnego katalogu plików.

<!-- doc-footer -->

---

> _Ta dokumentacja została wygenerowana za pomocą Claude (Anthropic) i jest utrzymywana przez VD171. Poprawki i ulepszenia są mile widziane, zobacz [CONTRIBUTING.md](pl-CONTRIBUTING)._
