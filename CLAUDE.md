# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Static HTML offer pages for new doTERRA clients (Polish), deployed to GitHub Pages.
No build system, no framework, no tests — plain HTML + Tailwind CDN + a small inline `<script>` per page.

- **Repo root** = its own git repo (the parent `~/MyProjects/doTERRA` is NOT a repo).
- **Live:** https://emilia-chodorowska.github.io/new-client-offer/ — remote `origin` = `emilia-chodorowska/new-client-offer`.
- **Deploy:** push to `main` → GitHub Pages publishes automatically. `.nojekyll` present (raw static serving). Per global rules: commit + push without asking.

## Layout

- `index.html` — **tylko przekierowanie na hub doTERRA** (`emilia-chodorowska.github.io/doterra-hub/`, od 20.10.2026). Listy ofert tu nie prowadzimy — linki do ofert są w hubie (panel „Oferty”, sekcja BOGO). Stara lista: `archive/oferty-2026-10.html`.
- One folder per offer = one self-contained landing page. Naming convention:
  - Month name in Polish: `styczen/`, `marzec/`, `kwiecien/`, `maj/`, `czerwiec/`, `november/`, `grudzien/`…
  - Audience/variant suffix: `-family`, `-kids`, `-vip`, `-bez-50pkt`, `-oferta-specjalna`, `-2`.
- `apteczka/` — evergreen "medicine cabinet" offer (not month-bound).
- `archive/` — retired offers (`archive/2025/`).
- Each offer folder contains: `index.html` (the page), `images/` + loose `img1.jpg`… (raw graphics, often multi-MB unoptimized), `social-preview.html` (1200x630 template) + rendered `social-preview.jpg`, sometimes `porownanie.html` (throwaway A/B graphic comparison for the user to pick an image).

## Offer page anatomy (`<offer>/index.html`)

New offers are made by **copying the previous month's folder and editing values** — they share one structure:

1. Full OG/Twitter meta block (absolute URLs to `https://emilia-chodorowska.github.io/new-client-offer/<folder>/social-preview.jpg`).
2. Tailwind CDN + Inter font + inline `:root` purple/green palette (`--purple #7E57C2`, `--green #4CAF50`).
3. Hero (`<h1>` month + kit name), "Zestaw zawiera:" product list (`#kit-list`), a promo banner (`Promocja 200PV: DARMOWY olejek …`).
4. **"Szczegółowa kalkulacja"** table (`#calculation-table`) with columns `POZA ZESTAWEM (PLN)` / `W ZESTAWIE (PLN)` and a `Suma` footer.

### Team mode + strike-through script (the one piece of logic)

Each page ends with an inline script keyed off `?team=true` in the URL:
- **Public view** (no param): the calculation table shows only the standard columns.
- **Team view** (`?team=true`): reveals hidden `.strike-column`s and per-row checkboxes (`.strike-toggle`). Checking a row strikes it in both the table AND the matching `#kit-list` item (linked by `data-product-name`), and live-recomputes the struck sums.
- Rows and list items are linked **by matching `data-product-name`** — keep these attributes identical between the `<li>` in `#kit-list` and its `<tr>` in the table, or striking breaks.
- Sums are parsed from cell text (`cells[3]` = POZA, `cells[4]` = W ZESTAWIE), stripping non-numeric chars and treating `,` as the decimal separator. Prices in the table use Polish format `1492,75`.

### Układ spłaszczony (od `wrzesien/` — wzorzec dla kolejnych miesięcy)

Górna część strony (nagłówek + zestaw + promo) jest spłaszczona, żeby mieściła się na ekranie
bez przewijania. **Sekcja kalkulacji zostaje bez zmian** — jedna tabela `#calculation-table`
z `<tfoot>`, dokładnie jak w poprzednich miesiącach (świadoma decyzja userki 01.09.2026:
próba rozbicia tabeli na dwie kolumny została cofnięta — „kalkulacja była ok").

- Kontener `max-w-5xl` — **ta sama szerokość karty co `wrzesien-kids/`** (decyzja userki 01.09.2026,
  po próbach z `7xl` i `6xl`); spłaszczenie robią zmniejszone paddingi (`py-3`, `my-1`, `gap-4`)
  i stopka `mt-6 pt-4`, nie szerokość.
- **Kolumny dopasowane do treści, nie na pół:** `#top-section` ma `md:grid-cols-[auto_1fr]`
  (zdjęcie zwęża się do własnej szerokości, „Zestaw zawiera" bierze resztę), a `#all-gratis-container`
  jest `flex`em z małym odstępem, nie siatką równych kolumn — inaczej między elementami robi się pustka.
- Podpisy pod gratisami: **sama nazwa produktu, bez pojemności** (decyzja userki 01.09.2026).
- Lista olejków w `#kit-list` ma `style="color: var(--text)"` (nie `--text-secondary`) i `w-fit mx-auto` —
  userka robi z tej sekcji zrzuty ekranu, szary tekst był na nich nieczytelny, a `w-fit` centruje
  blok listy dokładnie pod nagłówkiem.
- Przypis promo mówi wprost o **zamówieniu rejestracyjnym**, nie o dowolnym zamówieniu.
- **Promo w dwóch kolumnach:** tekst po lewej (`md:grid-cols-[minmax(0,0.85fr)_minmax(0,1.15fr)]`),
  zdjęcia gratisów po prawej w `grid-cols-4` z podpisami (nazwa + pojemność).
- **Tabela kalkulacji dostaje `max-w-5xl mx-auto w-full`** — szerszy kontener nie może jej rozciągnąć,
  bo kolumna PRODUKT robi się wtedy pusta w połowie.
- Wiersze gratisów są **tylko w tabeli**, nie w `#kit-list` — oznaczone zielonym „gratis 200PV".

## Pricing rules (CRITICAL — copied from parent CLAUDE.md, applies to every offer)

- **"POZA ZESTAWEM" = wholesale gross** (`wholesale_gross`), NOT retail. Be consistent with apteczka/maj baselines.
- **Promo headlines / hub promo text / og:description** (e.g. "DARMOWY olejek X o wartości …") → round to whole 10 zł, prefixed with **"ok."** (never the `~` character). Example: Salubelle wholesale 445,75 → "o wartości ok. 450 zł". Rounding = standard round-half-up on the tens (445,75 → 450; 76,25 → 80).
- **Detailed calculation table** (POZA/W ZESTAWIE columns + `Suma` footer) → exact, to the grosz, no rounding. The `W ZESTAWIE` sum must match the kit price exactly (e.g. 1492,75); adjust the last row by ±0,01 if needed for a perfect total.

## Product images & pricing data

Graphics and price metadata come from the shared CLI (not in this repo):
```
python3 ~/.claude/scripts/doterra-image.py --product Lavender --output <folder>/images/
python3 ~/.claude/scripts/doterra-image.py --product Salubelle --info   # JSON: pricing wholesale/retail net+gross, PV, URLs
```
`--info` returns the `pricing` block used to fill the calculation table. Lookup tries English name, then Polish name, then partial match. (Requires the local aroma-pricing Postgres DB on port 5433.)

## Publikacja nowej oferty — zawsze w Materiałach dla zespołu (decyzja userki 30.11.2026)

- Każda nowa oferta miesiąca (Apteczka, Family, Kids, sezonowe) → od razu post w Materiałach dla zespołu
  (`~/MyProjects/em-naturalnie-zespol/dane.json`, wzór: post `oferty-grudzien` / `oferty-listopad`, grafika z
  `~/MyProjects/grupa-facebook/grafiki-linkow/10-oferty.html`, miniatury 720×720 w `img/linki/`), plus identyczna kopia
  na grupie FB (zasady w `~/.claude/zasady/doterra.md`). Hub `doterra-hub` jest wygaszany — nie dodawaj tam linków.
- Przy publikacji nowego posta „Oferty i ceny” post poprzedniego miesiąca idzie do kolejki usunięć na 1. dzień nowego miesiąca
  (`python3 ~/MyProjects/grupa-facebook/automat-usuwanie/usun_posty.py dodaj --od RRRR-MM-01 --id oferty-<miesiąc> --tytul "Oferty i ceny · <miesiąc> RRRR"`);
  automat sam usuwa go wtedy z Materiałów i z grupy FB (`/miesiac`, krok 28).
- Nowy miesiąc o nazwie już zajętej przez zeszły rok: stary folder do `archive/<rok>/<month-en>/` (np. `grudzien/` → `archive/2025/december/`).

## Conventions

- Favicon: hub uses an inline SVG data-URI (green doTERRA leaf). Keep a favicon on every page per global rules.
- Polish content, informational tone (no marketing fluff) — see global CLAUDE.md.
- Social previews are 1200x630; render `social-preview.html` to `social-preview.jpg` (JPEG, keep under ~300 KB).
- Offer graphics (`img*.jpg`) are committed unoptimized and large (multi-MB) — that's existing practice, not a bug.
