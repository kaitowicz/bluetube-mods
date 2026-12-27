# bluetube-mods

Oficjalny modhub dla **[bluetube music](https://github.com/kaitowicz/bluetube)** — paczki modów (`.zip`) do importu w aplikacji: Ustawienia → Wygląd → **Przeglądaj mody**.

## Zawartość

- `manifest.json` — lista paczek (nazwa, kind, opis, URL) — z niego korzysta Modhub w aplikacji
- `packs/*.zip` — same paczki modów

## Rodzaje modów

| Prefiks | Kind | Co zmienia |
|---|---|---|
| `btheme-` | btheme | paleta animowanego tła (blobs/dust/stars/viz) |
| `theme-` | theme | pełna paleta UI (JSON: colors/vars) |
| `anim-` | anim | animacja tła (JS) |
| `viz-` | viz | styl wizualizera (JS) |
| `wtheme-` | wtheme | motyw widgetu Now Playing dla OBS |
| `qtheme-` | qtheme | wygląd panelu kolejki (CSS) |
| `ptheme-` | ptheme | układ paska odtwarzacza (CSS) |
| `otheme-` | otheme | wygląd nakładki w grach (CSS) |
| `lang-` | lang | paczka językowa (JSON: strings) |

## Dodawanie moda

1. Spakuj plik moda do `packs/<kind>-<id>.zip` razem z `manifest.toml` (`name`, `version`).
2. Dodaj wpis do `manifest.json` (nazwa, kind, opis, url na `raw.githubusercontent.com/.../packs/<plik>`).
3. Commit + push — Modhub w aplikacji zobaczy paczkę od razu.
