# 03 – MURaM → PINN: predikcija mapa intenziteta Sunčeve fotosfere

Nastavna vežba iz predmeta **Mašinsko učenje u astronomiji** (MATF, Univerzitet u Beogradu).
Autorka: Magdalena Bojanić

Cilj je da se PINN postupak primeni na kratku vremensku sekvencu MURaM simulacije Sunčeve fotosfere: na ranijim snimcima mape intenziteta trenira se jednostavan PINN sa redukovanom (advekciono-difuzionom) jednačinom, a predikcija za naredne snimke poredi se sa simulacijom i sa baseline-ovima. Naglasak je na fizičkom rezidualu, vremenskoj podeli bez curenja podataka i ograničenjima aproksimacije.

![Simulacija, PINN i greška](figures/07_pinn_predikcija.png)

## Sadržaj

| Fajl | Sadržaj |
|---|---|
| `muram_pinn.ipynb` | A. podaci, prostorno-vremenski skup i persistence baseline; B. redukovana PDE i izbor koeficijenata; C. trening PINN-a; D. rezultati; F. dopunski eksperimenti (težina PDE člana, Furijeova obeležja, novi vremenski segment); E. zaključak |
| `figures/` | grafici iz notebook-a (01–12) |
| `data/processed/` | izabrani isečak (`muram_isecak.npz`), metapodaci, rezultati baseline-a, PINN-a i dopunskih eksperimenata (JSON) |
| `pregled/` | animacija i pojedinačne slike 10 izabranih snimaka |
| `requirements.txt` | potrebni Python paketi |

## Podaci

- **Izvor:** M. C. M. Cheung, M. Rempel i sar. (2018), *A comprehensive three-dimensional radiative magnetohydrodynamic simulation of a solar flare*, Nature Astronomy 3, 160–166, https://doi.org/10.1038/s41550-018-0629-3
- **Arhiva:** Stanford Digital Repository, https://purl.stanford.edu/dv883vb9686 (licenca CC BY 3.0), fajl `I_out_every200steps.tar`: 300 mapa vertikalnog izlaznog (sivog) intenziteta, 512 × 256 piksela, 192 km/piksel, sa vremenom simulacije u zaglavlju. Arhiva NSO/DKIST navedena u uputstvu sadrži samo 3D kocke od 61 GB po promenljivoj, bez mapa intenziteta.
- **Izbor:** 10 uzastopnih snimaka pre erupcije, sa kadencom Δt ≈ 16,5 s, i isečak 64 × 64 piksela u mirnoj fotosferi. PINN se trenira na njegovom centralnom delu od 32 × 32 piksela (6,1 × 6,1 Mm). Snimci 0–6 služe za trening, a 7–9 za test.

Sirovi podaci nisu u repozitorijumu (158 MB). Notebook ih pri prvom pokretanju sam preuzima sa Stanforda u `data/raw/`.

## Metoda

- Redukovana PDE: ∂I/∂t + u₀ ∂I/∂x + v₀ ∂I/∂y − κ ∇²I = 0. Ovo je fenomenološka nastavna aproksimacija, a ne jednačina MURaM-a.
- Koeficijenti samo iz trening snimaka: u₀ i v₀ metodom najmanjih kvadrata (R² ≈ 0,02), κ iz skupa {0, 100, 1000} km²/s validacijom unutar trening segmenta, usvojeno κ = 0.
- PINN: ulaz (x, y, t) ili [Furijeova obeležja (x, y), t], 4 × 128 tanh, gubitak λ_data·MSE(podaci) + λ_PDE·MSE(rezidual) uz λ_data = 1 i λ_PDE = 1 u osnovnom modelu (u delu F λ_PDE ∈ {0; 0,01; 0,1; 1}), kolokacione tačke i u budućem intervalu, Adam + L-BFGS. Rezidual je u bezdimenzionim koordinatama sa koeficijentima preračunatim iz fizičkih jedinica.

## Rezultati

**Originalni PINN** (tanh MLP, λ_PDE = 1), RMSE/σ na isečku 32 × 32:

| Horizont | persistence | PDE iz poslednjeg snimka | PINN | MLP bez fizike |
|---|---|---|---|---|
| 1 korak (16 s) | **0,188** | 0,189 | 0,408 | 0,230 |
| 2 koraka (33 s) | **0,368** | 0,369 | 0,540 | 0,427 |
| 3 koraka (49 s) | 0,527 | **0,524** | 0,665 | 0,653 |

Originalni PINN ne pobeđuje persistence: redukovana jednačina objašnjava samo oko 2 % vremenske promene intenziteta, a tanh mreža ne uklapa dovoljno tačno sitnu granulaciju.

**Dopunski eksperimenti** (deo F): λ_PDE ∈ {0; 0,01; 0,1; 1} i Furijeova obeležja za prostorne koordinate (64 frekvencije, s = 3).

- Slab fizički član (λ_PDE = 0,01) daje najbolju predikciju za obe arhitekture, a jak član (λ_PDE = 1) kvari i uklapanje i predikciju.
- Furijeova obeležja smanjuju grešku rekonstrukcije trening snimaka 6–11 puta, a grešku predikcije za 15–36 %. Bolja rekonstrukcija ne znači srazmerno bolju predikciju.
- Unapređeni PINN (Furijeova obeležja, λ_PDE = 0,01), izabran na prvom segmentu, proveren je na **novom vremenskom segmentu** (iteracije 315 000 – 316 800) koji ranije nije korišćen:

| Novi segment, RMSE/σ | h = 1 | h = 2 | h = 3 |
|---|---|---|---|
| persistence | 0,196 | 0,367 | 0,513 |
| linearni trend (poslednja dva snimka) | **0,121** | 0,279 | 0,464 |
| originalni PINN | 0,408 | 0,538 | 0,653 |
| **unapređeni PINN** | 0,130 | **0,274** | **0,414** |
| Furijeova obeležja bez fizike | 0,123 | 0,283 | 0,455 |

Unapređeni PINN je bolji od persistence-a za 34 / 25 / 19 %. Na kratkom horizontu veliki deo dobitka potiče od vremenskog trenda u podacima (linearna ekstrapolacija je podjednako dobra), a prednost PINN-a je na dužim horizontima, gde slab fizički član drži ekstrapolaciju stabilnom.

![Novi segment](figures/12_novi_segment.png)

## Pokretanje

Otvoriti `muram_pinn.ipynb` u Google Colabu ili Jupyteru i pokrenuti sve ćelije. Ceo notebook (11 treninga) traje oko 1,5 h na CPU-u, a na GPU-u znatno kraće.
