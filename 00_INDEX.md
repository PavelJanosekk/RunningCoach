# Knowledge Base: Marathon Training

**Vytvořeno:** 18.9.2026 · **Aktualizováno:** 8.12.2026 (log do 29.11.; 8.12. tříslo L podruhé → domácí program `09`; hubnutí ukončeno, udržování do maratonu `07`)
**Cílový závod:** Vodafone Prague Marathon, **neděle 2.5.2027**
**Generálka:** Generali Prague Half Marathon, **sobota 3.4.2027**
**Cíl:** A = **3:40–3:50**, B = sub-4:00 (jistota), 3:30 bonus; dlouhodobě
zlepšovat rychlost. Závodní tempo podle PM 3.4.
**Aktuální fáze:** hlavní blok do 20.12. — **tříslo L podruhé** (27.10.; znovu
od LR 29.11., nejvíc LR 6.12.; 8.12. 2–3/10, poskoky 2–3, mírně i vně kyčle) po
týdnu ~40 km (5 běhů, T na pásu, LR 14) v deficitu; Copenhagen naposledy 11.11.,
lower 21.10. **Teď:** běh jen při poskocích ≤1 (Čt 10.12. easy 5 km na pásu),
domácí program tříslo + bok denně (`09`); Pá 11.12. poskoky pořád ≥2 → lékař + MR.
**Od 8.12. udržování až do maratonu** (`07`). Cíl 20.12. ~45 km / LR ~17 odložen (`04`).

## Obsah
| Soubor | Obsah |
|---|---|
| 01 | Profil sportovce, historie, tendence |
| 02 | Fyziologie: LTHR, zóny, VDOT, tempa, cíle, rozhodovací prahy |
| 03 | Kompletní tréninkový log (ze Stravy) |
| 04 | Plán do závodu, pravidla, návratový protokol, šablony týdne |
| 05 | Tréninková metodika a principy |
| 06 | Knihovna tréninků a kontrolní časy |
| 07 | Výživa, fueling, hydratace, suplementy, krevní test |
| 08 | Regenerace, volno kolem LR, nemoc |
| 09 | Silový trénink / hybrid |
| 10 | Vybavení, data, cestování |
| 11 | ERRATA — chyby v dřívějším koučování (číst před analýzou) |
| 12 | TODO, monitoring, otázky, kontrolní body, rizika |

## Rychlá fakta
- LTHR = **172 bpm** (30min TT 31.8.2026; retest 25.11. bez platného HR), max HR ≥181
- VDOT **~41,2** (retest 25.11.; Daniels 3:44, reálně ~3:46–3:49) · 3:40 potřebuje ~42,5–43
- 188 cm / **82,4 kg** (průměr 30.11.–6.12.) / ~15 % tuku · **od 8.12. udržování
  až do maratonu** (základ **2500** + běh, vzorec v `07`); hubnutí 21.10.–7.12.
  ukončeno (tříslo L 2× v deficitu)
- Easy = **138–153 bpm**, 5:45–6:15/km; prvních 10 min ≥5:45 podle tempa
- Threshold repy = **4:50–5:00/km, konec repu HR ≤168** (od 25.11.; cílit na ~4:55)
- Strides 15–20 s, 85–90 % (3:04–3:27 = horní hranice), po rovině / do kopce
- Objem před Indonésií: **34–39 km/týden**, 4 běhy · 5. běh od 30.11.
- Long run max: **16,02 km** (20.9.2026) · pravidlo LR ≤1,10× nejdelšího za 30 dní
- Od restartu 8.5.2026: 571,8 km (76 běhů); problémy: bok hýždě/stehna L
  v červenci (odeznělo, od 1.11. zase mírně), tříslo L 27.10. (odeznělo),
  **znovu od 29.11.** (8.12. 2–3/10 → domácí program `09`)

## Data ze Stravy
```
python3 scripts/strava.py list --after 2026-09-20   # přehled aktivit
python3 scripts/strava.py detail <id>               # km splity, laps, HR, RPE, popis
python3 scripts/metrics.py --after 2026-09-20       # EF, decoupling, čas nad HR prahy, GAP
python3 scripts/efficiency.py --after 2026-09-20    # tempo @ HR 147 z rovných ustálených úseků (trend)
```
Přihlašovací údaje v `.env` (gitignored), token se obnovuje sám.
Strava API je zdroj pravdy — neodhadovat z popisu.

## Data z Fitness Hub
`fitness-hub/` = denní export z aplikace sportovce: jídlo (zvážené, úplné),
váha, kroky, posilovna (série, RIR), týdenní přehled. Nejdřív `git pull`,
pak `fitness-hub/README.md`. Ručně neupravovat; prázdná buňka = neznámá hodnota.
