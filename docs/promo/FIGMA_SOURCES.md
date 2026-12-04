# Figma Promo Sources — MAX Mod 26.43.0 RS V5

- **Figma Design File:** [MAX Mod — Promo (26.43.0 V5)](https://www.figma.com/design/Cj8ngC037QviyBQJz9h1qT)
- **File Key:** `Cj8ngC037QviyBQJz9h1qT`
- **Exported PNGs (for comparison):** `C:\Users\JohNick\.gemini\antigravity\brain\c70f86d1-f8fe-4859-8b99-6ebadfe80dbb\scratch\promo\figma_export\`

---

## Structure

### Pages
1. `01 · Poster & Cards` (`0:1`) — `Poster (1600x900)` + 17 card frames `01-обзор` .. `17-система` (`1080x1920`).
2. `02 · Components & Tokens` (`1:33`) — reusable components (`Card`, `FeatureItem`).

### Components (`02 · Components & Tokens`)
- **`FeatureItem`** (`1:76`) — horizontal auto-layout card with 5px left `AccentBar`, emoji, title, and multi-line description (`Emoji#1:0`, `Title#1:1`, `Bullets#1:2`).
- **`Card`** (`1:83`) — `1080x1920` vertical auto-layout template containing:
  - `HeaderBar` (`MOD BY JOHNICK` bound to `brandName`, `CounterPill` with `Counter#1:3`)
  - `TitleSection` (`Eyebrow#1:4`, `Title#1:5`, `Subtitle#1:6`)
  - `HeroSlot` (bound by default to `holidayNotice` when no custom `HeroMockup` overlay is placed)
  - `FeatureList` (3 instances of `FeatureItem`)
  - `FooterBar` (`ProgressTrack` / `ProgressFill`, `FooterVersion` bound to `footerLabel`, `FooterDate` bound to `date`, `FooterGuide` bound to `guideLabel`)

### Variables
#### Collection 1: `Promo Release` (mode: `Current`)
| Variable | Value (V5) | Bound To |
|---|---|---|
| `version` | `26.43.0 V5` | Release version short |
| `versionFull` | `v26.43.0.5` | Poster top pill |
| `versionDisplay` | `MAX 26.43.0 RS V5` | Poster H1 title |
| `footerLabel` | `MAX 26.43.0 RS • V5 (v26.43.0.5)` | All 17 card footers |
| `build` | `6941` | Build number |
| `baseBuildLabel` | `База 26.43.0 (6941)` | Poster base pill |
| `date` | `4 декабря 2026` | Poster pill & all 17 card footers |
| `holidayNotice` | `🎄 Зимний Снег v2 (4 формы, 5 режимов ветра)` | Poster holiday pill & Card HeroSlot |
| `brandName` | `MOD BY JOHNICK` | Poster & all 17 card headers |
| `guideLabel` | `МОБИЛЬНЫЙ ГИД` | All 17 card footers |
| `archLabel` | `arm64 & arm7 • Main + Clone` | Poster arch pill |

#### Collection 2: `OLED Glass Palette` (mode: `Dark OLED`)
- Backgrounds: `bg/oled` (`#05070B`), `bg/card` (`#0C1017`), `bg/card-elevated` (`#121824`), `bg/glass` (`#141A26`)
- Borders: `border/glass` (`#242D3D`)
- Text: `text/primary` (`#F5F7FA`), `text/secondary` (`#9AA4B2`), `text/muted` (`#6B7585`)
- Accents: `accent/cyan` (`#38BDF8`), `accent/blue` (`#3B82F6`), `accent/emerald` (`#10B981`), `accent/purple` (`#A855F7`), `accent/amber` (`#F59E0B`), `accent/rose` (`#F43F5E`), `accent/indigo` (`#6366F1`), `accent/teal` (`#14B8A6`), `accent/pink` (`#EC4899`)

### Text Styles
- `Poster / Title`, `Poster / Subtitle`, `Poster / Card Title`, `Poster / Bullet`
- `Card / Brand`, `Card / Eyebrow`, `Card / Title`, `Card / Subtitle`, `Card / Feature Title`, `Card / Feature Body`, `Card / Footer`, `Card / Pill`

---

## How to Update for V6 (Variables & Text Only)

1. **Open the Variables panel** in Figma (`Local variables` -> `Promo Release`).
2. **Update release tokens:**
   - `version` -> `26.43.0 V6` (or new base version)
   - `versionFull` -> `v26.43.0.6`
   - `versionDisplay` -> `MAX 26.43.0 RS V6`
   - `footerLabel` -> `MAX 26.43.0 RS • V6 (v26.43.0.6)`
   - `build` / `baseBuildLabel` -> new build number if stock base changed
   - `date` -> new release date
   - `holidayNotice` -> update or clear seasonal notice as needed
3. **Update changed feature text** directly on the `Poster (1600x900)` quadrant bullets and on any affected `Card` instance (`Title`, `Subtitle`, `Feature 1..3` component properties, or `HeroMockup` chips).
4. **Update counts if cards are added/removed:** update `Counter` (`01 / NN`) and `ProgressFill` width (`(index / total) * 960`).
5. **Export:** select `Poster (1600x900)` and frames `01-обзор` .. `17-система` -> Export PNG (`1x`) -> place into `gh-repo/docs/promo/` when ready for release.
