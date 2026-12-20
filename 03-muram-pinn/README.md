# 03 – MURaM → PINN: predikcija mapa intenziteta Sunčeve fotosfere

Nastavna vežba iz predmeta **Mašinsko učenje u astronomiji** (MATF, Univerzitet u Beogradu).
Autorka: Magdalena Bojanić

Cilj je da se PINN postupak primeni na kratku vremensku sekvencu MURaM simulacije Sunčeve fotosfere: na ranijim snimcima mape intenziteta trenira se jednostavan PINN sa redukovanom (advekciono-difuzionom) jednačinom, a predikcija za naredne snimke poredi se sa simulacijom i sa baseline-ovima. Naglasak je na fizičkom rezidualu, vremenskoj podeli bez curenja podataka i ograničenjima aproksimacije.

![Simulacija, PINN i greška](figures/07_pinn_predikcija.png)

## Sadržaj

| Fajl | Sadržaj |
|---|---|
| `muram_pinn.ipynb` | A. podaci, prostorno-vremenski skup i persistence baseline; B. redukovana PDE i izbor koeficijenata; C. trening PINN-a; D. rezultati; E. zaključak |
| `figures/` | grafici iz notebook-a (01–08) |
| `data/processed/` | izabrani isečak (`muram_isecak.npz`), metapodaci, rezultati baseline-a i PINN-a (JSON) |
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
- PINN: ulaz (x, y, t), 4 × 128 tanh, gubitak λ_data·MSE(podaci) + λ_PDE·MSE(rezidual) uz λ_data = λ_PDE = 1, kolokacione tačke i u budućem intervalu, Adam + L-BFGS. Rezidual je u bezdimenzionim koordinatama sa koeficijentima preračunatim iz fizičkih jedinica.

## Rezultati (RMSE/σ na isečku 32 × 32)

| Horizont | persistence | PDE iz poslednjeg snimka | PINN | MLP bez fizike |
|---|---|---|---|---|
| 1 korak (16 s) | **0,188** | 0,189 | 0,408 | 0,230 |
| 2 koraka (33 s) | **0,368** | 0,369 | 0,540 | 0,427 |
| 3 koraka (49 s) | 0,527 | **0,524** | 0,665 | 0,653 |

PINN ne pobeđuje persistence baseline. Redukovana jednačina objašnjava samo oko 2 % vremenske promene intenziteta, pa fizički član uglavnom „zamrzava“ mapu, a mreža ne uklapa dovoljno tačno sitnu granulaciju (RMSE/σ ≈ 0,20 već na trening snimcima). Mali PDE gubitak u budućem intervalu ne znači dobru predikciju, jer pretpostavljena jednačina ne opisuje pravu dinamiku granulacije. Detaljna diskusija je u delu E notebook-a.

## Pokretanje

Otvoriti `muram_pinn.ipynb` u Google Colabu ili Jupyteru i pokrenuti sve ćelije. Trening oba modela traje oko 7 minuta na CPU-u, a na GPU-u kraće.
