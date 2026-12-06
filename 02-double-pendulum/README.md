# 02 – Dvostruko klatno: od Lagrangiana do PINN-a

Praktični zadatak iz predmeta **Mašinsko učenje u astronomiji** (MATF, Univerzitet u Beogradu).
Autorka: Magdalena Bojanić

Cilj zadatka je da se jednačine kretanja dvostrukog klatna izvedu iz Lagrangiana, reše pouzdanim numeričkim integratorom, a zatim ugrade u fizički informisanu neuronsku mrežu (PINN). PINN se kritički poredi sa referentnim rešenjem.

![Rešenje: PINN prema referenci](figures/12_pinn_B_uglovi.png)

---

## Sadržaj foldera

| Fajl | Sadržaj |
|---|---|
| `double_pendulum_reference.ipynb` | Geometrija, energije, Euler–Lagrangeove jednačine, provera SymPy-jem, referentno rešenje (DOP853 i RK4), konvergencija, očuvanje energije, haotičnost |
| `double_pendulum_pinn.ipynb` | PINN sa četiri izlaza: početni model iz uputstva (A), poboljšani model (B), nezavisna evaluacija, robustnost, diskusija, odgovori na pitanja za odbranu |
| `figures/` | Svi grafici iz oba notebook-a (01–06 referenca, 10–17 PINN) |
| `results_summary.csv` | Numerički rezultati svih PINN treninga (jedan red po treningu) |
| `requirements.txt` | Potrebni Python paketi |


---

## (i) Odakle su jednačine

Fizički model je iz rada:

> R. Bannister (2001), *The Double Pendulum: Numerical Solution in the Lagrange Formulation*, University of Reading, https://www.met.reading.ac.uk/~ross/Physics/DP1.html (§1–§5)

Pretpostavke: dve tačkaste mase, krute bezmasene šipke, kretanje u ravni, gravitacija, bez trenja i spoljne pobude.

Polazi se od Lagrangiana L = T − V, gde je

- T = ½(m₁+m₂)l₁²ω₁² + ½m₂l₂²ω₂² + m₂l₁l₂ ω₁ω₂ cos(θ₁−θ₂)
- V = −(m₁+m₂)gl₁ cos θ₁ − m₂gl₂ cos θ₂

Euler–Lagrangeove jednačine daju sistem M(θ)α = b(θ, ω), gde je α = dω/dt:

- M₁₁ = (m₁+m₂)l₁²,  M₁₂ = M₂₁ = m₂l₁l₂ cos Δ,  M₂₂ = m₂l₂²,  Δ = θ₁ − θ₂
- b₁ = −m₂l₁l₂ sin Δ ω₂² − (m₁+m₂)gl₁ sin θ₁
- b₂ = +m₂l₁l₂ sin Δ ω₁² − m₂gl₂ sin θ₂
- det M = m₂l₁²l₂²(m₁ + m₂ sin²Δ) > 0

Jednačine su izvedene ručno (vidi `izvodjenje/`) i nezavisno proverene SymPy-jem: SymPy kreće samo od koordinata, sam računa T, V, L i Euler–Lagrangeove jednačine, i razlika prema ručnom izvođenju je simbolički 0 (numerički 6·10⁻¹⁴ u 1000 nasumičnih stanja).

Za integraciju i PINN koristi se sistem prvog reda sa stanjem y = [θ₁, θ₂, ω₁, ω₂] i ẏ = [ω₁, ω₂, α₁, α₂].

## (ii) Konvencija uglova

- Tačka vešanja je (0, 0), osa x nadesno, osa y nagore.
- θ₁ i θ₂ se mere **od vertikale nadole**, u radijanima. Pozitivan ugao je otklon udesno.
- θ₂ je ugao druge šipke prema vertikali, **ne** prema prvoj šipki.
- x₁ = l₁ sin θ₁, y₁ = −l₁ cos θ₁;  x₂ = x₁ + l₂ sin θ₂, y₂ = y₁ − l₂ cos θ₂.
- Jedinice SI. Parametri eksperimenta: m₁ = m₂ = 1 kg, l₁ = l₂ = 1 m, g = 9,81 m/s², y(0) = [0,3; 0,2; 0; 0], interval [0, 3] s.

![Provera konvencije uglova](figures/01_geometrija.png)

## (iii) Šta je preuzeto, a šta je samostalno urađeno

### Preuzeto iz izvora (Bannister, 2001)
- fizički model i jednačine kretanja (§1–§2), prelazak na sistem prvog reda (§3), metod RK4 (§4).

### Preuzeto iz nastavnog uputstva („Dvostruko klatno: od Lagrangiana do PINN-a“, MATF)
Kod iz uputstva je korišćen kao skela, skoro doslovno:
- funkcija desne strane `rhs` (rešavanje M α = b sa `np.linalg.solve`) i funkcija energije;
- poziv `solve_ivp` (DOP853, rtol = 10⁻¹¹, atol = 10⁻¹²) i parametri prvog eksperimenta;
- **početni PINN (model A):** mreža 3 × 64 sa tanh, float64, normalizovano vreme s = t/T, četiri reziduala, skale [1, 1, g, g], 200 kolokacionih tačaka, Adam 3000 koraka, gubitak 𝓛_fiz + 10·𝓛_IC;
- osnovna evaluacija (RMSE uglova i brzina, provera energije, grafik uglova);
- predloženi koraci dijagnostike (§12), uključujući ideju tvrdog početnog uslova i Adam + L-BFGS;
- pitanja za usmenu odbranu (§15).

### Samostalno urađeno
- ručno izvođenje T, V, L, obe Euler–Lagrangeove jednačine, M, b i det M (`izvodjenje/`);
- pokretanje, provera i tumačenje svih rezultata.


## (iv) Kako se reprodukuju rezultati

1. Instalirati pakete: `pip install -r requirements.txt` (ili otvoriti notebook-e u Google Colabu, gde su svi paketi već instalirani).
2. Pokrenuti **prvo** `double_pendulum_reference.ipynb`, pa `double_pendulum_pinn.ipynb` (Run all). Oba notebook-a se pokreću iz ovog foldera, a grafici se upisuju u `figures/`.
3. Trajanje na CPU-u: referentni notebook nekoliko sekundi, PINN notebook oko 20 minuta (8 treninga). Na GPU-u je brže, a brojevi se mogu neznatno razlikovati.
4. Semena: model A seme 7, model B seme 7, robustnost semena 0, 1, 2; nasumični raspored tačaka seme 123. Svi proračuni su u float64.
5. Okruženje u kome su dobijeni rezultati: Python 3, NumPy, SciPy 1.18, SymPy 1.14, PyTorch 2.15 (CPU).

## (v) Šta PINN postiže i gde greši

### Referentno rešenje
- DOP853 se menja za manje od 10⁻⁹ kad se tolerancija pooštri; relativna promena energije je ~10⁻¹³.
- Sopstveni RK4 ima izmereni red tačnosti 4,25 i za h = 0,005 s se slaže sa DOP853 na 5·10⁻⁸.

| | |
|---|---|
| ![Referentno rešenje](figures/02_referenca.png) | ![Energija](figures/05_energija.png) |
| ![Konvergencija RK4](figures/04_rk4_konvergencija.png) | ![Putanje masa](figures/03_putanje.png) |

### PINN

| | A (početni, iz uputstva) | B (poboljšani) |
|---|---|---|
| RMSE θ₁ / θ₂ [rad] | 5,5·10⁻² / 8,0·10⁻² | 3,3·10⁻⁴ / 4,7·10⁻⁴ |
| najveća greška ugla [rad] | 0,125 | 8,8·10⁻⁴ |
| RMSE ω₁ / ω₂ [rad/s] | 0,30 / 0,42 | 1,9·10⁻³ / 2,7·10⁻³ |
| max \|E(t) − E(0)\| [J] | 0,22 | 2,3·10⁻³ |
| vreme treninga (CPU) | 12 s | 139 s |

- **Model A** ima mali gubitak (1,4·10⁻³), ali loše rešenje: hvata samo sporo oscilovanje, a propušta brži mod, i energija opada za 0,22 J. Mali gubitak nije dokaz dobrog rešenja.
- **Model B** se poklapa sa referencom na oko 0,1–0,2 % amplitude. Greška raste kroz vreme (od ~10⁻⁵ do ~10⁻³ rad), jer se male greške reziduala nagomilavaju. Reziduali na test mreži su reda 10⁻⁴ i najveći su na krajevima intervala.
- **Robustnost:** svih 6 treninga (3 semena × 2 rasporeda tačaka) uspeva, sa RMSE uglova od 1·10⁻⁴ do 2·10⁻³ rad. Rasipanje zbog semena (do ~13×) veće je od uticaja rasporeda tačaka.

| | |
|---|---|
| ![Model A](figures/10_pinn_A_uglovi.png) | ![Gubitak B](figures/13_pinn_B_gubitak.png) |
| ![Greška kroz vreme](figures/14_greska_kroz_vreme.png) | ![Reziduali na test mreži](figures/15_reziduali_test.png) |
| ![Energija PINN](figures/16_energija_pinn.png) | ![Histogram greške](figures/17_histogram_greske.png) |

### Haotičnost
Za θ₁ = θ₂ = 2,5 rad perturbacija od 10⁻⁶ rad raste eksponencijalno, i posle ~6 s putanje su potpuno različite, iako obe čuvaju energiju. I razlika usled promene tolerancije integratora raste istom brzinom, pa u haotičnom režimu ni referenca nije pouzdana tačku po tačku posle ~15 s. Divergencija putanja je osobina sistema, a ne greška metoda.

![Haos](figures/06_haos.png)

### Kada PINN nije bolji od integratora
Za direktno rešavanje ove ODE integrator je bolji u svakom pogledu: tačnost ~10⁻¹¹ prema ~10⁻⁴, vreme ~0,1 s prema ~140 s, a za novi početni uslov ne treba novi trening. PINN rešava globalni problem optimizacije bez garancije da je našao minimum, greške se kroz vreme nagomilavaju, a duži intervali i haotični režim su još teži. PINN ima smisla kod inverznih problema (procena nepoznatih parametara iz merenja), kod spajanja nepotpunih ili zašumljenih podataka sa fizikom i kad je potrebno glatko, diferencijabilno rešenje.

---

## Literatura i izvori

1. R. Bannister (2001), *The Double Pendulum: Numerical Solution in the Lagrange Formulation*, University of Reading. https://www.met.reading.ac.uk/~ross/Physics/DP1.html — osnovni izvor modela (§1–§5).
2. M. Raissi, P. Perdikaris, G. E. Karniadakis (2019), *Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations*, Journal of Computational Physics 378, 686–707. — opšti PINN pristup.
3. PyTorch documentation: Automatic differentiation (autograd). https://docs.pytorch.org/docs/stable/autograd.html
4. SciPy documentation: `scipy.integrate.solve_ivp`. https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html
5. SymPy documentation. https://docs.sympy.org
6. Nastavno uputstvo „Dvostruko klatno: od Lagrangiana do PINN-a“, Mašinsko učenje u astronomiji, Matematički fakultet, Univerzitet u Beogradu.
