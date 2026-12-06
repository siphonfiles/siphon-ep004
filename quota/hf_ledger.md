# Registrul cotei Hugging Face ZeroGPU — ep. 004

Regula: cel mult 40 min de cotă pe zi (plănuit ≤ 38), start la **≥ 25 h** după startul real precedent. Ora României.

| Start real | Ce s-a generat | GPU raportat (s) | Cotă estimată (min) | Eșecuri | Următorul start cel mai devreme |
|---|---|---|---|---|---|
| 2026-11-25 03:31 | (ultima rulare a ep. 003, referință) | — | — | — | 2026-11-26 04:31 |
| 2026-11-26 04:32 | ziua 1: portrete ținută (3, 18 s) · ilustrații set1 (33, 466 s) · birou Qwen (99 s) · LongCat i1+i2 (04:52–05:04, ambele bune) | 583 + 2 clipuri | ~13 + ~21,4 = ~34 | 0 (desk: doar copierea a căzut, fără cotă în plus) | 2026-11-27 05:32 |
| 2026-11-27 05:34 | ziua 2: LongCat i3, a9, a10 bune (321/319/328 s); **b7 eșuat** („GPU task aborted” după ~245 s, limita de 240 s GPU a Space-ului) | 3 clipuri + 1 abort | ~32 + până la ~11 pierdute = ≤ ~43 (≤ ~$0,30 din credite; cifra exactă o vede proprietarul pe pagina HF) | b7 (nu se reia azi) | 2026-11-28 06:34 |

## Plan ziua 1 (start cel mai devreme 26 nov 2026, 04:31; programat 04:32)
| pas | estimare cotă |
|---|---|
| outfit-ref portrait: 3 portrete Z-Image (burgundy_crewneck, wine_merino, oxblood_cotton) | ~1 min |
| outfit-ref desk: Qwen-Image-Edit-2511, 40 pași, pe portretul ales | ~3 min |
| illustrations `illustrations/ep004/set1.json`: 33 imagini Z-Image 2048x1152 | ~7,5 min |
| LongCat 720p DBCache faster: `thomas_e4_i1`, `thomas_e4_i2` | ~21,4 min |
| **total** | **~33 min** (≤ 38, fără credite) |

Zilele 2–6: câte 3 clipuri/zi (~32 min), în ordinea i3, a9, a10 · b7, b15, c7 · c10, d9, d15 · e8, f6, g5 · k5, k6 (+ rezervă pentru o refacere).

## Plan ziua 2 (start 27 nov 2026, 05:33)
Refaceri ilustrații t1_sealed_box, a7_empty_wallets, d11_drain (~1 min) + clipurile i3, a9, a10 (~32 min) → ~33 min.

**26 nov, 11:15:** proprietarul vede 32 min consumate (estimarea mea: ~34). Rămân 8 min → 27 de imagini (`set3_extra.json`, ~6,3 min) → total ~38,3 min. Refacerile t1/a7/d11 se mută aici, deci ziua 2 = doar i3, a9, a10 + ce rămâne pe imagini.

**Plan revizuit (26 nov, 11:20):** zilele 2–4 doar clipuri, câte 4/zi (3 în cota gratuită + al 4-lea cu ~$0,30 din credite): ziua 2 i3, a9, a10, b7 · ziua 3 b15, c7, c10, d9 · ziua 4 d15, e8, f6, g5 · ziua 5 k5, k6 (+ rezervă pentru refaceri). Cost estimat: ~$0,30 × 3 = ~$0,90.

**26 nov, 11:15–11:25 (set3_extra):** 27 de imagini, **457,9 s GPU (~7,6 min)** — mai mult decât estimarea (~17 s/imagine, nu 14). Total ziua 1 ≈ 32 (văzut de proprietar) + 7,6 ≈ **~39,6 min**, sub 40. Lecție: pentru calcule folosește ~17 s/imagine.

**26 nov, 11:57:** proprietarul vede **38,2/40 min** → 1,8 min rămase → 5 imagini (~85 s, `set4_tail.json`: b13 refăcută + 4 variante utile) → ~39,6 min. Un clip (~10,7 min) ar fi luat ~$0,9 din credite într-o zi cu imagini → nu.

**26 nov, 12:00 (set4_tail):** 5 imagini, 79,5 s GPU. Prima pornire (11:58) a picat înainte de generare (jobul nu ajunsese încă pe GitHub), fără cotă. Ziua 1 închisă la ~39,5 min. **Ziua 1 gata; nimic altceva pe HF până la 27 nov, 05:33.**

**27 nov:** b7 a căzut pe limita de 240 s a Space-ului public (al 4-lea clip la rând; primele trei au mers normal). Se reface în ziua 5, împreună cu k5, k6. Zilele 3–4 rămân cu 4 clipuri; dacă al 4-lea cade din nou, revin la 3 clipuri/zi.

**27 nov, 08:50 (captura proprietarului):** ZeroGPU **40,0/40 min, „Over usage”**; credite $11,03 → **$11,02**; „Current period usage” $40,97 → $40,98. Deci ziua 2 a costat **$0,01**, iar trecerea pe credite funcționează. b7 a fost oprit la ~0,1 min după pragul de 40. Cauza rămâne nedovedită: limita de 240 s a Space-ului (clip mai lent) sau oprire la trecerea pragului. Test fără cost: al 4-lea clip din ziua 3; dacă pică la fel → 3 clipuri/zi.

**28 nov, 06:36 (ZIUA 3, start real):** longcat-batch cu b15, c7, c10, d9 (4 clipuri 720p; al 4-lea din credite, ≤ $2/zi). Ziua 4 cel mai devreme 29 nov, 07:36.

**28 nov, 07:28 (ziua 3, rezultat):** toate 4 clipurile au ieșit (b15 322 s, c7 318 s, c10 318 s, d9 318 s de așteptare; 720p). Verificat pe cadre: aceeași față, pulover vișiniu, birou identic. Al 4-lea clip a trecut peste 40 min fără „GPU task aborted” → căderea lui b7 din ziua 2 nu vine din depășirea cotei (rămâne probabilă limita de 240 s pe un GPU mai lent). Cost estimat: ~42,7 min cotă → ~$0,27 din credite (de confirmat pe pagina de billing). Rămân 4 clipuri/zi: ziua 4 (≥ 29 nov 07:36) d15, e8, f6, g5 · ziua 5 k5, k6, b7. Thomas: 9/16.

**28 nov, 10:20 (ziua 3, la cererea proprietarului):** 2 imagini pentru thumbnail (`set5_thumb.json`, portofel subțire generic, fără logo), ~35 s GPU peste cotă ≈ $0,06 din credite.

### 28 nov 2026 — ep. 005, din credite (excepția proprietarului, în afara cotei zilnice)
- Imagini Z-Image: 49 (run-1, 769 s de ceas) + 8 refăcute (run-2, 115 s) ≈ **$1,4**.
- Ținuta lui Thomas pentru ep. 005: 3 portrete Z-Image (21 s) + birou Qwen-Image-Edit ≈ **$0,3**.
- Nu schimbă startul zilei 4 pentru clipurile ep. 004 (29 nov, 07:40).

**29 nov, 07:41:** pornirea a căzut în 36 s înainte de orice apel HF (căile joburilor fără folderul `ep004/`), deci **zero cotă consumată**.

**29 nov, 08:34 (ZIUA 4, start real):** longcat-batch cu d15, e8, f6, g5 (4 clipuri 720p; al 4-lea din credite, ≤ $2/zi). Ziua 5 cel mai devreme 30 nov, 09:34: k5, k6, b7 (ultima zi de clipuri).

**29 nov, 08:57 (ziua 4, rezultat):** toate 4 clipurile au ieșit (d15 322 s, e8 322 s, f6 318 s, g5 318 s de așteptare; 720p). Verificat pe cadre (0,2 / 2 / 4,5 s): aceeași față, pulover vișiniu, birou identic. Al 4-lea clip din credite (~$0,3, ca în ziua 3). Thomas: 13/16. Ziua 5 (ultima) cel mai devreme 30 nov, 09:34: k5, k6, b7.

**30 nov, 09:36 (ZIUA 5, ultima, start real):** longcat-batch cu k5, k6, b7 (3 clipuri 720p, în cota gratuită). Run 46375039147.

**30 nov, 09:43 (ziua 5):** k5 reușit (720p, verificat pe cadre). k6 a căzut după ~75 s: Space-ul a anulat cererea (`CancelledError`), fără clip; s-au consumat cel mult ~1–2 min de cotă. **09:47:** k6 și b7 repornite în aceeași zi, tot în cota gratuită (~10,7 + ~2 + ~21,4 ≈ 34 min din 40). Run 46376448315.

**30 nov, 09:59 (ziua 5, rezultat):** k6 (320 s) și b7 (321 s) reușite, 720p, verificate pe cadre. **Thomas 16/16 — generarea pentru ep. 004 s-a încheiat.** Cotă estimată azi ~34 min, $0. Clipurile Thomas pentru ep. 005 pot începe de la următoarea zi de cotă (cel mai devreme 1 dec, 10:36).

**1 dec, 09:59 (EP. 005, ziua 1, start real):** cota resetată (confirmat de proprietar). longcat-batch în `siphon-ep005` cu i1, i2, i3, a9 (720p; al 4-lea din credite, ~$0,3). Run 46602977430. Reset estimat: 24 h după primul apel → ziua 2 la **2 dec, 10:01** (a10, b8, b9, c9), apoi ziua 3 (d10, d11, e7, f7) și ziua 4 (h5, h7, k6, k7), fiecare la +24 h 2 min. Notă: reamintirea veche de la 10:37 de azi e caducă (lotul a pornit deja).

**1 dec, 10:30 (ziua 1, rezultat):** i1, i2, i3 reușite (cota gratuită); a9 căzut o dată („GPU task aborted”, ~4,5 min), reluat 10:22 și reușit. Peste cotă ≈ **~$1,2 din credite** (excepție acceptată de proprietar). **Regulă nouă (Proprietarul, 1 dec): nimic din credite de acum — max 3 clipuri/zi.** Thomas ep. 005: 4/16. Zilele 2–5: 2–5 dec, start 10:01 pe 2 dec.

**2 dec, 10:02 (EP. 005, ziua 2, start):** longcat-batch în `siphon-ep005` cu a10, b8, b9 (720p, doar cota gratuită, fără reîncercări). Run 46837650962. Ziua 3: **3 dec, 10:04** (c9, d10, d11); apoi e7, f7, h5 (4 dec); h7, k6, k7 (5 dec).

**2 dec, 10:24 (ziua 2, rezultat):** a10, b8, b9 reușite (720p, 5 s, cota gratuită, $0), verificate pe cadre: aceeași față, cămașă bleumarin + cardigan, birou ep. 005. Thomas ep. 005: **7/16**.

**3 dec, 10:05 (EP. 005, ziua 3, start):** longcat-batch în `siphon-ep005` cu c9, d10, d11 (720p, cota gratuită, fără reîncercări). Ziua 4: **4 dec, 10:07** (e7, f7, h5); ziua 5: h7, k6, k7.

**3 dec, 10:27 (ziua 3, rezultat):** c9, d10, d11 reușite (720p, cota gratuită, $0), verificate pe cadre. Thomas ep. 005: **10/16**.

**4 dec, 10:08 (EP. 005, ziua 4, start):** longcat-batch în `siphon-ep005` cu e7, f7, h5 (720p, cota gratuită, fără reîncercări). Ziua 5: **5 dec, 10:10** (h7, k6, k7).

**4 dec, 10:29 (ziua 4, rezultat):** e7, f7, h5 reușite (720p, cota gratuită, $0), verificate pe cadre. Thomas ep. 005: **13/16**.

**5 dec, 10:11 (EP. 005, ziua 5, start):** longcat-batch în `siphon-ep005` cu h7, k6, k7 (ultimele; 720p, cota gratuită, fără reîncercări).

**5 dec, 10:32 (ziua 5, rezultat):** h7, k6, k7 reușite (720p, cota gratuită, $0). **Thomas ep. 005: 16/16, gata.** Total ep. 005 din credite: doar ziua 1 (~$1,2). Cota HF e liberă de mâine (6 dec, 10:13) pentru ep. 006.

**6 dec, 12:11 (EP. 008, ziua 1, prima folosire a cotei azi):** ținuta nouă a lui Thomas (3 portrete Z-Image ~25 s + biroul cu Qwen-Image-Edit ~99 s ≈ 2 min de cotă). **12:33:** longcat-batch în `siphon-ep008` cu i1, i2, i3 (720p, cota gratuită, fără reîncercări, fără credite). Ziua 2: **7 dec, ~12:13** (a11, a12, b10); apoi c6, d1, d7 (8 dec); e1, e4, e11 (9 dec); f1, f7, g8 (10 dec).

**6 dec, 13:50 (ziua 1, rezultat):** i1 reușit (12:46). i2 oprit de Space după ~3,5 min (CancelledError, zero cadre), reluat la 13:00 în cota gratuită → reușit. i3 pornit la 13:15 cu acordul proprietarului (13:13: „dacă nu se încadrează în cotă, va lua din credite, e ok”) → reușit; depășire estimată ~1 min de cotă (~$0,1–1 din credite). Thomas ep. 008: **3/15**. Ilustrațiile ep. 008 (set1, ~4 min) mutate după clipurile de mâine. Ziua 2: **7 dec, ~12:15** (a11, a12, b10).
| 2026-12-06 ~15:24–15:28 UTC | Voice Studio ZONOS3: 3 generări de ~16–22 s (vocea nouă pentru canalul „How it works?”), din credite, acordul proprietarului | ~1–2 min (estimat) | credite |
