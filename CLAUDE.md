# CLAUDE.md – Elektrotehnika: Digitalna radionica

Upute za Claudea (Claude Code i claude.ai) koji radi na ovom repozitoriju. Pročitaj cijelu datoteku prije prve izmjene.
Na ovom projektu rade dvije Claude sesije (Claude Code na računalu i Claude u oblaku na claude.ai), pa je **repozitorij jedini izvor istine**: prije rada uvijek `git pull`, nakon rada `git commit` i `git push`.

---

## 1. O projektu

- **Kolegij:** Elektrotehnika R (Tehnički fakultet Rijeka, studij računarstva). Aplikaciju koriste i studenti Elektrotehnike na studiju mehatronike i robotike te drugih kolegija (izbor kolegija u profilu).
- **Nositelj:** prof. dr. sc. Nino Stojković. **Izvode:** mr. sc. Branka Dobraš, dr. sc. Alen Jakoplić (vlasnik repozitorija i aplikacije).
- **Adresa:** https://alenjakoplic.github.io/elektrotehnika/ (živa) i …/test.html (testna).
- **Što je:** web-aplikacija za vježbanje gradiva: lekcije, Vježba s prilagodljivom razinom (Elo, 1–10), Zadaci s brojevima, priprema i probna KZ1, ljestvice, dnevni izazov, zadaci dana, značke, ankete, povratne informacije, analitika za nastavnika.
- **Korisnici:** oko 30–50 aktivnih studenata, većina s mobitela.
- **Administratori:** profili u tablici `admins` (Alen, mare912, ns). Vide karticu **Nastavnik** (Povratne, Analitika).

---

## 2. Stalna pravila (uvijek vrijede)

1. **Odgovaraj na hrvatskom.**
2. **Kad Alen traži prijedloge, prvo ponudi nekoliko opcija** (s preporukom), a tek onda radi.
3. **Sav tekst koji vide studenti mora biti rodno neutralan.** Ne „dobio/la”, „zaboravio si”, „riješio si”; koristi bezlične oblike („Točno, +2 boda”, „riješeno je”, „spremno”).
4. **Radi samo na `test.html`.** `index.html` mijenjaj **tek kad Alen napiše „objavi”**.
5. **Kod „objavi” NE dodaji ništa u „Što je novo” (VERS/NEWS)** osim ako to izričito traži („objavi i dodaj u što je novo”). Za veće novosti on sam kaže.
6. **Nakon svake promjene funkcionalnosti ažuriraj „O aplikaciji”** (pomoć unutar aplikacije).
7. **Svaka promjena baze ide u zasebnu SQL datoteku** `sql/supabase-dodatak-<tema>.sql` koju Alen sam pokreće u Supabase SQL Editoru. Dodaj je i u `sql/README.md`. Napiši mu točno što da pokrene.
8. **Gdje postoji više vrsta zadataka ili pitanja, administratoru omogući da isproba svaku vrstu** (npr. izbornik „Usredotoči se na vrstu pitanja”, „Drugi zadatak” u probnoj KZ, „Isprobaj anketu”).
9. **Kad Alen piše s mobitela:** izmjenu stavi samo u `test.html` i vrati snimku zaslona (Playwright) da vidi kako izgleda.
10. **Prije objave** napravi popis što sve da provjeri na testnoj verziji.
11. Kad je nešto nejasno ili se ne slaže s materijalima kolegija, pitaj prije nego što napraviš.
12. Na kraju posla kratko: što je promijenjeno, je li na testu ili objavljeno, koji SQL treba pokrenuti, što da isproba.

---

## 3. Sigurnost (nikad ne kršiti)

- **Nikad ne traži niti koristi** Supabase *service_role / secret* ključ, lozinku baze ili Alenovu prijavu. U HTML-u je samo javni *publishable / anon* ključ.
- **Tablice su zaključane** (RLS uključen, `revoke all … from anon, authenticated`). Aplikacija sve radi preko **RPC funkcija** `security definer` s `set search_path = public`.
- **Administratorske funkcije** provjeravaju:
  ```sql
  if not exists(select 1 from admins a join profiles p on p.id = a.profile_id where p.token = p_token) then raise exception 'forbidden'; end if;
  ```
  Administratorski gumbi i prikazi vidljivi su samo kad `isAdmin` (RPC `is_admin`) vrati true.
- **Repozitorij je javan.** Materijale kolegija koje Alen pošalje (tekstovi i snimke predavanja, AV, skripte, izvedbeni plan, rezultati, popisi studenata) **nikad ne stavljaj u repozitorij**, ni privremeno. Drži ih samo izvan repozitorija (npr. u scratchpadu sesije). `.gitignore` ih blokira (`kontekst/`, `*.docx`, `EtRpred*`, `ETR_AV*`…), ali prije svakog commita provjeri `git status` da nema takvih datoteka. U aplikaciju ide samo sadržaj napisan na temelju njih (pitanja, lekcije). (2. 11. 2026. tekstovi predavanja greškom su bili javni 40 min, povijest je prepisana.)
- **Izvozi su anonimizirani:** bez nadimka, imena, PIN-a, tokena i e-maila (nadimci → S001, S002…).
- **Tijekom probne KZ studenti ne mogu mijenjati zadatke** (gumb „Drugi zadatak” samo za administratora / test).
- **Sadržaj koji se otključava** (npr. dnevni izazov nakon 100 riješenih pitanja) skriva se i na poslužitelju (`daily_ok`), ne samo u sučelju.
- Administratori se ne broje u statistici studenata (analitika, `admin_feature_stats`).

---

## 4. Datoteke i objava

```
index.html                     živa verzija (studenti)
test.html                      testna verzija – JEDINA datoteka koju mijenjaš
supabase.sql                   osnovna shema baze (+ neki dodaci na kraju)
sql/supabase-dodatak-*.sql     svi kasniji SQL dodaci, sql/README.md = popis i redoslijed
UPUTE-digitalna-radionica.md   upute za kolege koji žele napraviti sličnu aplikaciju
EtR_f1.pdf/png, EtR_f2.pdf/png formule za kolokvij (otvaraju se u pregledniku)
prezentacija.html              prezentacija aplikacije za nastavnike (zasebna datoteka; poveznica na dnu „O aplikaciji”)
prezentacija/slike/*.webp      snimke zaslona za prezentaciju (anonimizirano, S001…)
prezentacija/prva-verzija.html rana verzija (prvi commit), radi bez baze; prefiks pohrane 'cvoriste-prva:'
prezentacija/verzije/DD-MM.html snimke aplikacije po danima (slajd 8), bez baze i brojača; prefiks 'cvoriste-vDD:' (od 22. 12. 'cvoriste-vDD-MM:')
icon-*.png, favicon, easter-egg-2.jpg
```

### Razlike test.html ↔ index.html (jedine tri)

| | test.html | index.html |
| --- | --- | --- |
| prefiks lokalne pohrane (3 mjesta) | `'cvoriste-test:'` | `'cvoriste:'` |
| `<title>` | `Elektrotehnika (test)` | `Elektrotehnika: Digitalna radionica` |
| oznaka u zaglavlju | `<span …>TEST</span>` iza „Elektrotehnika” | nema |

`IS_TEST` se izvodi iz prefiksa: `const IS_TEST='cvoriste-test:'.includes('test');`. Na testu su uključene testne mogućnosti (npr. KZRES prikaz, „(test) vrati kao nepročitano”, izbor vrste u probnoj KZ).

### Objava („objavi”)

```bash
git pull
python3 - <<'PY'
s=open('test.html').read()
s=s.replace("'cvoriste-test:'","'cvoriste:'")
s=s.replace('<title>Elektrotehnika (test)</title>','<title>Elektrotehnika: Digitalna radionica</title>')
b='<span style="font-size:14px;background:var(--mark);color:#1C2B3A;padding:2px 8px;border-radius:4px;vertical-align:middle">TEST</span>'
s=s.replace(' '+b,'').replace(b,'')
assert "'cvoriste-test:'" not in s and '>TEST</span>' not in s
open('index.html','w').write(s)
PY
git add index.html && git commit -m "Objava: …" && git push
```

Prije objave: isprobaj index.html (Playwright, poglavlje 9) – `IS_TEST` mora biti false, naslov bez „test”.
Commit poruke završavaju s:
```
Co-Authored-By: Claude <noreply@anthropic.com>
```
(ili trailer koji zada okruženje). Prije veće promjene napravi backup (zip repozitorija bez `.git`).

---

## 5. Arhitektura koda (test.html, ~800 KB, jedna datoteka)

- Čisti HTML + CSS + JavaScript + SVG, bez build alata. Vanjske skripte: `@supabase/supabase-js@2.57.4` (jsDelivr) i GoatCounter (anonimni posjeti, `gcSend(path,title)`). Fontovi: Atkinson Hyperlegible (tekst), Barlow Condensed (naslovi, sheme), Inter.
- **Teme:** CSS varijable `--paper --sheet --grid --ink --muted --line --btn --mark --ok --bad`, svijetla i tamna (prefers-color-scheme + `data-theme`). Novi kod koristi samo te varijable.
- **Novi kod se umeće neposredno prije** završnog:
  ```js
  view='home';
  boot();
  ```
  na kraju glavne skripte. Iza toga je samo skripta s animacijama (`<script>` ispred `</body>`) i `<style id="anim">`.
- **Wrapper uzorak:** postojeće funkcije ne prepisuj, nego ih omotaj:
  ```js
  {const _old=renderHome;renderHome=function(){const r=_old.apply(this,arguments);try{/* dodatak */}catch(e){}return r}}
  ```
  Function declarations su globalne pa se mogu preusmjeriti. Pazi: neke su `async` (`renderAn`, `chStart`, `chNext`) – omotač mora biti `async` i `await`.
- **MutationObserver na `main`** koristi se za dodavanje elemenata nakon rendera (npr. gumb ⤢ za povećanje, traka izazova, „Vježbam bez bodovanja”). Observer je asinkron – u testovima pričekaj ~100 ms.

### Glavne globalne varijable i funkcije

| Ime | Značenje |
| --- | --- |
| `main` | `<main id="main">`, sav sadržaj prikaza |
| `view` | trenutni prikaz: `home`, `kz`, `lesson`, `practice`, `zad`, `progress`, `board`, `bank`, `help`, `exam`, `fb` (Nastavnik) |
| `render()` | iscrtava trenutni `view` (puno wrappera) |
| `prof()` | profil prijavljenog korisnika (objekt u `state.profiles`) |
| `save()` | sprema `state` lokalno (`Store`) i nakon 1,2 s na poslužitelj (`pushState` → RPC `save_state`) |
| `Store.get/set` | localStorage s prefiksom `cvoriste:` / `cvoriste-test:` |
| `Remote`, `session` | Supabase klijent i sesija (`session.token`) |
| `isAdmin` | true za administratore |
| `modbar()` | traka „Odaberi gradivo” na vrhu prikaza |
| `fbModal(html)` | skočni prozor (`#fbm`), vraća element |
| `toast(t)` | kratka poruka na dnu |
| `fmt(x)` | broj s jednom decimalom i zarezom; `zN(x)` broj s decimalnim zarezom |
| `sub(x)` | indeksi u oznakama (R12 → R<sub>12</sub>) |
| `$(sel)` | `document.querySelector` |
| `zgDate()` | današnji datum u Zagrebu `YYYY-MM-DD` |

### Profil (`prof()`), najvažnija polja

`ratings[topic]={r,n,c}` (razina, broj, točnih), `module` (trenutno gradivo), `tags`, `wrong[{id,due}]` (pitanja koja se vraćaju), `recent`, `boost[topic]` (Lakši/Teži), `answered`, `zad` (Zadaci: `t[type].g` itd.), `kz` (priprema i probne KZ1: `sims`, `best`, `stage`), `grades` (Moji bodovi KZ1/KZ2/KZ3/lab), `week={id,pts}` (tjedni bodovi), `quest` (zadaci dana), `chal[day]` (dnevni izazov), `les[module]` (napredak lekcija), `fbs` (ankete: `'100'`, `kz`, `g:<topic>`, `gn:<topic>`, `last`, `next100`), `newsSeen`, `freeMode`, `freeN`, `freeT`, `course`, `colors`, `qlog`.

---

## 6. Gradiva i pitanja

### Vježba (prilagodljiva razina)

| Gradivo (`p.module`) | Naziv | Izvor pitanja | Render |
| --- | --- | --- | --- |
| `serpar` | Serija ili paralela | `QS` (iz `BANK.nets`) | `renderSerpar` |
| `ruk` / `rukC` | Ukupni otpor / kapacitet (svođenje korak po korak) | `QS`, mreže `NETS` | `renderRuk`, `rkMerge`, `rkDrop` |
| `estat` | Elektrostatika (smjer sile/polja, omjeri, nul-točka…) | `EQ` (157 pitanja) | `renderEstat`, `pickEstat` |
| `kont` / `cvor` | Konturne struje / naponi čvorova (koraci) | `QS` | `metRender`, `metSteps` |
| `thev` / `nort` | Theveninov / Nortonov teorem (koraci) | `QS` (TV*, TN*) | `thRender`, `thStart` |
| `mag` | Magnetsko polje ravnih vodiča | `MGQ` | `renderMag` |

- `chAll()` = `QS + EQ + MGQ`; `chFind(id)` traži pitanje po id-u.
- **Vrste pitanja:** `q.type`, nazivi u `TYPENAME` (npr. P, Z, V, D za ruk; S „Mreža s izvorima” za serpar; J, G, M za metode; TD, TO, TE, TU… za teoreme; `KS` „Kratki spoj i slijepa grana” i `AB` „Stezaljke na mjestu otpornika” za ruk). Izbornik „Usredotoči se na vrstu pitanja” postavlja `testType`.
- **Zadaci s trikom u Ukupnom otporu** (`RKTR={KS,AB}`): generiraju se pri učitavanju (`rkGenTricks`, `rkGenShorts`), izvedene mreže su u `RK_DNETS`. Student klikom na jedan otpornik može ga izbaciti kao kratko spojen / bez struje (`rkDrop`, `rkClass`, `rkUseful` – dvopovezane komponente). Provjereno numerički na svim otpornicima.
- **Oznake zamki:** `TAGNAMES` (analitika „Gdje zapinju”).
- **KZ2 (auvod, aser, apar, akom):** pitanja u `ACQ` (dodaju se i u `QS`), višestruki izbor (`acOpts`), render `renderAc`. Male pitalice (9. 11.): `t_ef`, `t_wf`, `t_ff`, `t_fz`, `s_nf`/`p_nf`, `s_od`/`p_od`. **U Vježbi nema računanja s kalkulatorom** (kao u KZ1): pitanja su pojmovna ili s brojevima za napamet (amplitude k√2, ω = kπ), a računski zadaci su u kartici Zadaci. **Zadaci korak po korak** `s_kk`/`p_kk` su bez brojeva (u svakom koraku bira se točan izraz, npr. Z = √(R² + (X_L − X_C)²)): `q.steps=[{t,opts,ans,ex}]`, `renderAcSteps` (jedan pokušaj po koraku, postupak se ispisuje lijevo, na kraju `applyResult(q, udio točnih)`); izuzeti iz izazova (`chShort`) i ispita. **Naučena pitanja:** `p.qm[id]` = broj uzastopnih točnih; s `QM_N=2` pitanje se više ne bira dok ima nenaučenih (omotač `pickQuestion`, samo KZ2), u Vježbi „naučeno X od Y”.
- **KZ2 (2) – novo gradivo „ispočetka” (26. 11. 2026.):** Alen gradivo za KZ2 radi ponovno, gradivo po gradivo; nova gradiva imaju u nazivu **(2)**, staro (auvod, aser, apar, akom) za sada ostaje. Prvo: **`ser2` Serijski RLC spoj (2)** i **`par2` Paralelni RLC spoj (2)** – vektorski dijagram prema EtRpred10, AV 6 i AV 7. Vidljivo **samo na testu**: `AC2=IS_TEST`; na živoj verziji kod postoji, ali gradiva nisu registrirana (profil koji je zadnji put bio na `ser2`/`par2` vraća se na `aser`/`apar`). Kad Alen kaže da ide uživo, `AC2` postavi na `true` (i dogovori što sa starim gradivima).
  - Pravila crtanja (iz predavanja i AV): serija – prvo **struja I** vodoravno (zajednička), zatim naponi redom kako su elementi spojeni, svaki iz vrha prethodnog (U_R →, U_L ↑, U_C ↓), rezultanta U od početka prvog do vrha zadnjeg, φ i karakter. Paralela – prvo **napon U**, struje I_R →, I_L ↓, I_C ↑, rezultanta I. Pamtilica „medo prelazi ULICU” (U L I: na L prvo napon pa struja; I C U: na C prvo struja pa napon). U paraleli veća struja teče kroz manji X (zamka: X_L < X_C ⇒ induktivno). Fazni kut uvijek φ = β_u − β_i: induktivno > 0, kapacitivno < 0 (i u paraleli, iako je struja na slici ispod osi; AV 7.1 računa kut admitancije sa suprotnim predznakom).
  - Kod: `vdC(kind,spec,dom,o)` sklop (`spec` npr. `'R1LR2C'`, `dom` 'L'/'C'/'='), `vdGeo`, `vdSvg(c,st)` dijagram (lanes za preklopljene okomite vektore kao u AV 7.1, smještaj oznaka bez preklapanja, `ghost` = 4 klikabilna smjera `data-vdg`, `vals` = oznake s brojevima), `vdNet(c,o)` shema (`hl`, `pot` bojice, `cur` strelice struja, `labs`). Lekcije: `vdPlay` (korak po korak, `data-vdl`), `vdQuiz` (kviz na slajdu). Vježba: `VDQ` (dodaju se i u `QS`, `ACK`, `ACM`, `ACZ`, `KZMODS.kz2`), id-jevi VS01…/VP01…; vrste `vs_*`/`vp_*`: `crt` (Nacrtaj vektorski dijagram, `q.draw`, `vdRender`/`vdStep`: što prvo → [usporedba L i C] → smjer svakog vektora klikom → rezultanta → karakter; 2 pokušaja po koraku, bodovi `1 − 0,15·greške` kao kod Metoda; izuzeto iz ispita), `smj`, `prv`, `dij` (opcije su sličice dijagrama `svg.vdth`), `gr`, `kar`, `dul`, `tr`. **Bez brojeva u Vježbi.** Zadaci: `vdZGen` (vrste u `ZKINDS.ser2/par2`), nakon „Prikaži rješenje” vektorski dijagram u mjerilu lijevo ispod sheme (`#zdiag`).
  - Dodatak 27. 11.: mreže s **dva otpornika** na različitim mjestima (crtanje, „koji dijagram”, „pronađi grešku”, trokut: R₁ + R₂ odnosno G₁ + G₂; lekcija `vp5` „Dva otpornika paralelno”). Nova pitanja dodaju se **na kraj** bloka svake vrste spoja (pomoćne `addDraw`, `addDij`, `addGr`), pa stari id-jevi ostaju (sada VS01–VS49, VP01–VP50). Zadaci: vrsta **`cijeli`** „Cijeli zadatak” (u(t) s ω = 100π, 10³ ili 10⁴, nasumičan redoslijed R/R₁, R₂, L, C; sve struje ili naponi, Z ili Y, φ, dijagram), a `ut` sada ima više ω (`vdW`, `pLC`, `vdLt`). Oznake u dijagramu izbjegavaju i druge oznake i nacrtane crte.
- **Objava 27. 11. 2026.:** nova gradiva KZ2 su **glavna** (`AC2=true`, nazivi bez „(2)”): `ser2, par2, kzp2, kon2, cvr2, rez2`. Stara (`auvod, aser, apar, akom`) skrivena su iz izbornika (`OLDKZ2`, profil se preusmjerava `OLDMAP`) i dostupna u **`prethodna.html`** (snimka žive verzije prije objave, ista pohrana `cvoriste:`, traka s poveznicom natrag); poveznica `#prevlink` ispod izbora gradiva i na Ljestvici. `prethodna.html` se ne mijenja. SQL: `supabase-dodatak-kz2-nova-gradiva.sql` (ukupna ljestvica).
- **Metode izmjeničnih mreža (2) (27. 11. 2026.):** `kzp2` Kompleksni zapis (2), `kon2` Konturne struje (2), `cvr2` Naponi čvorova (2), `rez2` Rezonancija (2) (`AM2`, `AM2K`; u izbornicima iza `par2`). Na živoj verziji profil s tih gradiva vraća se na `akom`. Prema skripti (pogl. 5), predavanjima i AV 8 i 9: fazori s **amplitudama** (skripta) ili **efektivnim** vrijednostima (AV), oba zapisa se uče; namjerno se koriste različiti zapisi istog elementa (jX_L = jωL, −jX_C = X_C/j = 1/(jωC) = −j/(ωC)).
  - Kod: kompleksni brojevi `Cx`, `cAdd`, `cMul`, `cDiv`, `cMod`, `cAng`, `cSolve`, `cTxt` (pazi: `cAbs`/`cArg` su stare funkcije za nizove). Mreža je ljestvica kao u KZ1: `amC(sp)` (`sp={W,V:[{e,s,pol,dir,n}],T:[{e,s,pol,dir,w,n}],d}`; `n` = zadana imena elemenata), `amMeshEq`, `amNodeInfo`, `amSolveMesh`, `amSolveNode` (provjereno: obje metode daju iste struje grana), crtež `amSvg(c,o)` (`meshes`, `nodes`, `hl`, `sel`, `vals`/`labs`, `arrow` = strelica tražene struje uz element).
  - Vježba: `AMQ` (id-jevi CX…, MK…, MV…, RZ…; dodaju se i u `QS`). „Postavi jednadžbe” (`k2_crt`, `c2_crt`, `q.amSteps`): `amGen` (40 mreža, isto sjeme), `amSteps`/`amOpts`/`amRender` – broj jednadžbi, elementi klikom, zbroj impedancija/admitancija i predznaci odabirom ponuđenog zapisa (zapis `q.ns`: 'X', 'w', 'w2'), bodovi `1 − 0,15·greške`, naučeno uz udio ≥ 0,8; izuzeto iz ispita. Ostalo su pitanja s ponuđenim odgovorima bez kalkulatora (`x_*`, `k2_poj`, `c2_poj`, `r_*`).
  - Lekcije: `amLessons()`; `amPlay` (korak po korak na mreži `AMEX`, iste brojke u obje metode: İ₁ = 0,4 + j0,2 A, İ₂ = 0,2 − j0,4 A), `amQuiz`, tablice `amTab`. Šalabahter „sve na jednom mjestu”: `AKSD`, `aksHtml` (kartice Zapisi, Elementi, Fazori, Petlje, Čvorovi, Rezonancija, Sustav), na vrhu Vježbe, Lekcije i Zadataka tih gradiva.
  - Zadaci: `amZGen`, mreže `amZnet` (najviše 2 nepoznanice, rezonancija: L i C u istoj grani → vodič, L ∥ C → uklone se; rješenje pokazuje pojednostavljenu mrežu i provjerava da daje istu struju), rješenje supstitucijom (bez Cramerova pravila, to se ne radi na nastavi) i i(t); kompleksni rezultati kao Re/Im s istom jedinicom (`amFc`), komponente < 6 % modula se ne traže.

- **Snaga i trokut snage, Thevenin i Norton (27. 11. 2026.), objavljeno navečer 27. 11. (`AC3=true`):** `sn2` „Snaga i trokut snage”, `tn2` „Thevenin i Norton” (lagana verzija) (`AM3`, `AM3K`, u izbornicima iza `rez2`; grana za `AC3=false` vraća profil na `rez2`). Snaga prema skripti (pogl. 3.2 i 4.3) i AV 6 i 7: efektivne vrijednosti, P = UI cos φ [W], Q = UI sin φ [VAr], S = UI [VA], Ṡ = U̇·İ* (uz amplitude ½·U̇ₘ·İₘ*), trokut snage: P vodoravno, Q gore (induktivno) ili dolje (kapacitivno), S hipotenuza, φ između P i S. Thevenin prema skripti i AV 8: Ė_T (prazni hod), Ż_T (izvori ugašeni), İ_N = Ė_T/Ż_T, priključnice A i B.
  - Kod: `AM3Q` (id-jevi PS…, TH…; zadaci korak po korak u formatu `q.steps` → `renderAcSteps`, izuzeti iz ispita), `snTri(P,Q,o)` i `triDraw` (trokut s oznakama izvan trokuta), `snThumb` (sličice za odabir trokuta), `amSvg(c,{term:true,srcLab})` crta otvorene priključnice A i B umjesto zadnje okomite grane. Lekcije `am3Lessons()`, Zadaci `am3ZGen` (snaga: `el`, `mj` mreža s jednim izvorom s provjerom po otpornicima i trokutom u rješenju, `kom`, `dva`; Thevenin: `A`, `B`, `N`, `tr`; formule provjerene prema rješenju cijele mreže). Šalabahter Ż/Ẏ prikazuje se i u ovim gradivima.

- **Priprema za KZ2 i probna KZ2 (27. 11. 2026.), zajedno s `AC3` (objavljeno):** kartica u izborniku zove se **KZ** (prije KZ1); na vrhu je izbor KZ1 / KZ2 (`kzWhich`, `kzSelBar`, pamti se u `p.kzSel`; nakon datuma KZ1 zadano KZ2). `renderKZ2` ima iste stadije kao KZ1 (`K2S1` Vježba po gradivima s gumbom Lekcija, `K2S2` Zadaci, pragovi `KZR`; `kz2State`), stanje u `p.kz2={sims,best,stage}`. Probna KZ2 traje **95 minuta** (`kzTick`), KZ1 65 min. `kz2Start`, `kzSim.k='kz2'`, omotači `kzPickTask`/`kzFinish`, `kz2Fix` (tekstovi KZ2 u probnoj). Raspodjela (`kz2PickTask`): 1. vektorski dijagram 60 % paralela / 40 % serija (`cijeli`); 2. 65 % naponi čvorova / 35 % konturne struje, od toga 50 % s L i C u rezonanciji (serija ili paralela); 3. 60 % snaga i trokut snage (`sn2` `mj`), 25 % Norton, 15 % Thevenin; 4. (2 boda) 60 % impedancija mreže, modul i kut (`kzp2` `imp`, `amImpZ`, crtež s priključnicama lijevo `amSvg(c,{termL:true})`), 40 % ostali lakši zadaci. Ljestvica: kartica „Probna KZ2” (`renderBoardKZ2`, RPC `leaderboard_kz2`, SQL `sql/supabase-dodatak-kz2-probna.sql`). Vježba Kompleksni zapis: dodani zadaci „Impedancija mreže korak po korak” (`x_imp`, CX41–CX52). **Obavijest na Početnoj** (`kz2Home`, `#kz2home`, omotač `renderHome` unutar `if(AC3)`, samo Elektrotehnika R): gdje se bira gradivo za KZ2 (gumb „Prebaci na gradivo za KZ2” → `kzPick`, „Pokaži gdje” ističe `#kzhome`), Lekcija/Vježba/Zadaci, „Otvori pripremu za KZ2” i pravila otključavanja probne KZ2 s napretkom iz `kz2State`; sklapa se sama nakon prvog klika u njoj ili nakon 3 dana prikaza (`Store 'kz2hn'`, `'kz2hd'`; „Prikaži” otvara samo do kraja posjeta, `kz2Sess`). **Odbrojavanje do KZ2** (`KZ2D` = 8. 12. 2026. 8:00, omotač `kzBanner`, `#kzban[data-kz2]` odmah ispod pozdrava; klik vodi na KZ → KZ2), klikovi u statistici `ev('kz2','banner',…)`.
  - **Probna KZ2 otključana svima** od `KZ2_OPEN_FROM` (pon 7. 12. 2026. 00:00) do `KZ2D` (`kz2OpenAll`, na testu odmah): omotač `renderKZ2` uključi `#kz2go`, na Početnoj `#kz2all` umjesto `#kz2home` (kao `KZ_OPEN_ALL` za KZ1 27. 10., ali bez teksta o nagradi).
  - **Uz odabran KZ2 sve iz gradiva za KZ2** (blok ispred `view='home'`): Preporuka (`zr2` → zadaci s brojevima za gradivo KZ2), Zadaci dana (`qKz`/`qKzCur`, skupine `K2S1`/`K2S2`, `qZG`; `p.quest.kz` pamti kolokvij; pri promjeni kolokvija novi zadaci samo ako u današnjima nema napretka). Dnevni izazov je isti za sve: dan nakon KZ1 `chTopics` bira samo skupine `CHG2` (dodane u `CHG`), `chShort` izbacuje `steps`/`amSteps`/`draw`, omotač `chStartQ` postavlja `acq` za pitanja KZ2.

- **KZ3 – elektronika (gradiva 21. i 22. 12. 2026.; `AC4=true`, **objavljeno 22. 12. 2026.** bez probne KZ3 i bez nove verzije u „Što je novo”):** gradiva prema AV 10–14: `dio3` Poluvodička dioda (AV 10), `bjt3` Bipolarni tranzistor: struje (AV 11), `bjf3` Bipolarni tranzistor: ZB, ZE i frekvencija (AV 12), `jfe3` JFET (AV 13), `mos3` MOSFET (AV 14) (`AM5`, `AM5K`; registrirana u `KZMODS.kz3`, `MODS`, `TOPICS`/`MODNAME`/`STNAME`, ratings). Blok ispred `view='home'`. `overall` ne broji KZ3 gradiva s n = 0; `#prevlink` se ne prikazuje uz KZ3. Vježba je bez računanja (postavljanje formula, dijelovi postupka, crtanje dio po dio); Lekcija = teorija + kako se rješavaju zadaci iz Vježbe i Zadataka; Zadaci = brojčani zadaci kao na AV. `AC4=false` skriva sve za KZ3.
  - **Gotova gradiva** su u `AM5R` (Lekcija + Vježba, plan se za njih više ne prikazuje) i `AM5Z` (Zadaci; traka „Vrsta zadatka” uz KZ3 `data-zt3`, `kzPick` i provjera kolokvija u `render` znaju za KZ3).
  - **`dio3` Poluvodička dioda (21. 12. 2026.)** prema skripti (pn-dioda) i AV 10. Crteži: `d3PN` (građa i simbol), `d3Circ` (izvor, dioda, R; `plusTop`, `dir`), `d3Two` (dvije diode paralelno, `rev` = D2 okrenuta), `d3Kar` (U-I karakteristika: `stage` 0–6 za crtanje dio po dio, `ge`, `hot`/`cool`, `tcmp` 'I'/'U', `thumb`, `wrong` za sličice). Lekcija `d3Lessons()` (20 slajdova, kvizovi `amQuiz` d3q1–d3q4). Vježba `AM5Q` (id-jevi DI01…, nova pitanja na kraj), vrste `d_pol`, `d_skl`, `d_kar`, `d_crt` (crtanje karakteristike: `q.svg` je getter koji crta prema `acSt.pick.length`), `d_shk`, `d_ut`, `d_tem`, `d_mat`, `d_dv`, `d_kk` (postupci AV 10.1, 10.2, 10.3/10.4 korak po korak, bez računanja); koraci izuzeti iz ispita i izazova. Zadaci `d3ZGen` (`ZKINDS.dio3`: `tu` ista struja i nova temperatura, `ti` isti napon, `dv` dvije diode; kvadratna jednadžba k·t² − (R + k)·t + R = 0 rješava se formulom (−b ± √(b² − 4ac))/(2a) s uvrštenim brojevima, t = 1 je trivijalno rješenje). **Alenova pravila (21. 12.):** u Vježbi nema nikakvog računanja, ni lakog (pitanja traže formulu ili postupak); u tekstovima za studente nema prečaca t = R/k ni „diskriminanta je (R − k)²”, samo formula za kvadratnu jednadžbu. Umirovljena pitanja u listama `mc` zamijenjena su s `null` (id ostaje zauzet, npr. DI07, DI08, DI11), a zamjene su dodane na kraj (DI95…). Pitanja o karakteristici imaju `q.kex={f,ge,hot}`: nakon odgovora omotač `renderAc` lijevo crta `d3KarEx` (karakteristika s oznakama, istaknute su one iz `f`: kv, up, rad, rev, brk, os, ge, hot). Oznake: m = korektorni faktor (koeficijent injekcije), T = ϑ + 273, I_S2/I_S1 = (n_i2/n_i1)², −1 se zanemaruje samo uz U ≫ m·U_T. Provjera: 900 generiranih zadataka uspoređeno s nezavisnim izračunom iz teksta zadatka.
  - **`bjt3` Bipolarni tranzistor: struje (21. 12. 2026.)** prema skripti (str. 31–49), predavanju i AV 11. Crteži: `d4Sec` (elementarni presjek kao na AV 11: E–B–C, kontakti, baza uzemljena, izvori U_EB/U_CB, struje priključnica (sve ulaze), šuplje (obrubljene) strelice nosilaca kao na AV 11: široka strelica većinskih nosilaca emitera, luk rekombinacije iz nje prema dolje i strelica iz priključka baze koja se grana gore (I_R) i ulijevo u emiter (injekcija); elektroni crtkano/plavo, šupljine puna linija/crveno, tanke strelice = smjer struje (uz elektrone); legenda ispod crteža uvijek (`o.leg=false` je skriva), I_CB0; `show` = skup dijelova `D4P`/`d4Show(n)`, `ghost` = klikabilni izbor `data-d4g` (`polE`, `polC`, `flow`, `reg`, `jun`), `vals` = iznosi), `d4Sym` (simbol), `d4Elem` (tri pravokutnika), `d4Pol(t,eb,cb)`/`d4PolAll` (sheme polarizacija za četiri područja rada, npn i pnp, slajd 3; dodir povećava shemu), `d4Out` (izlazne karakteristike ZB/ZE, npn/pnp, točka A; pnp ima osi −I_IZ, −U_IZ). Lekcija `b4Lessons()` (18 slajdova; `d4Play` = presjek dio po dio s gumbima `data-d4l` unutar slajda). Vježba (id-jevi BT01…, u `AM5Q`): `b_crt` i `b_upis` su `q.d4` (vlastiti prikaz `d4Render`/`d4Steps`/`d4Adv`, 2 pokušaja po koraku, bodovi 1 − 0,15·greške; `b_crt` = crtanje dio po dio, `b_upis` = bira se formula, iznos se sam upiše; izuzeti iz ispita i izazova), `b_tip`, `b_pod`, `b_str`, `b_kar` (MC), `b_kk` (točka A korak po korak, `q.steps`). Formule `d4Forms(npn)`, račun `d4Calc` (komponente su iznosi, I_E, I_B, I_C s predznakom; npn: I_nE = −γ·I_E, I_pE = −I_E − I_nE, I_C = I_nC, I_B = I_pE + I_R; pnp: I_pE = γ·I_E, I_C = −I_pC, I_B = −I_nE − I_R). Zadaci `d4ZGen` (`g` AV 11.1/11.2, `k` AV 11.3/11.4 s `d4Out`), nakon rješenja presjek s iznosima lijevo (`#zdiag4`, `zad.c4`). Provjera: 800 generiranih zadataka (nezavisni račun iz teksta i I_E + I_B + I_C = 0).
  - **`bjf3` Bipolarni tranzistor: ZB, ZE i frekvencija (22. 12. 2026.)** prema skripti (str. 36–58), predavanju i AV 12. Crteži (`d5T` = tekst s indeksom koji vraća osnovnu crtu): `d5Net(sp,t,{show ⊂ D5N+'rel', ghost:'in'|'out'})` shema spoja, `d5Out(sp,t,{show ⊂ D5O, ghost:'zero'|'reg', one:{y,par}, real, ma})` izlazne karakteristike s brojevima i područjima rada, `d5Hf({show ⊂ D5H, vals, pt, ghost})` graf h_fe(f) (`d5Hx` = položaj točke), `d5Pi({cc, labs, hl, ghost, ks})` visokofrekvencijski π-sklop, `d5Sig` istosmjerna struja + mali signal. Lekcija `b5Lessons()` (24 slajda; `d5Play(id,naslov,[[slika,tekst]…])` = slajd dio po dio). Vježba BF01–BF85: `f_shm`, `f_crt`, `f_hf`, `f_pi` su `q.d4` s `q.mk` (`net`/`out`/`hf`/`pi`; koraci u `d5Steps` imaju slike `b()` prije i `a()` poslije, prikaz je `d4Render`), `f_spo`, `f_str`, `f_kar`, `f_frk`, `f_nad` (MC; `q.aft()` = slika koja se pokaže nakon odgovora), `f_kk` (postupci AV 12.1–12.4 i matematika, `q.steps`). Bez računanja. Zadaci `d5ZGen` (`s` AV 12.1/12.2, `h` AV 12.3, `n` AV 12.4; U_T zaokružen na 4 decimale, 0,0259 V pri 300 K), uz rješenje `#zdiag5` (`zad.c5`, `d5ZDiag`). Formule: |h_fe| = β/√(1 + (2πf·r_b'e·(C_e + C_c))²), f_β = 1/(2π·r_b'e·(C_e + C_c)), f_T = √(β² − 1)·f_β ≈ β·f_β, r_b'e = U_T/I_B i g_m = I_C/U_T (zadnje dvije nisu na listu s formulama), α = I_C/(−I_E). Provjera: 1200 generiranih zadataka nezavisnim računom iz teksta, rezultati AV 12 potvrđeni.
  - **`jfe3` JFET (22. 12. 2026.)** prema skripti (str. 64–89), predavanju i AV 13. Crteži: `d6Sec(t,{xs, xd, pz, show ⊂ D6S+'dim'+'car'+'cur', bias, mark, ghost:'reg'|'side'})` presjek s kanalom i osiromašenim područjem (`xs`/`xd` = 0…1 na strani uvoda/odvoda, `pz` = pomak točke dodira), `d6Sym`, `d6Net(t,{show ⊂ D6N, ghost:'arr'|'in'|'out'})` simbol s naponima, `d6Out(t,{show ⊂ D6O, I0, U0, cv, up, dot, gm, ghost:'zero'|'knee'|'reg'})` izlazne karakteristike (računaju se iz izraza, `cv` = vlastite krivulje za zadatke), `d6Tr(t,{show ⊂ D6T, pts, tan, sym, ghost:'side'|'pt'|'slope'})` prijenosna (n lijevo, p desno od okomite osi, kao na AV), `d6Both(k,crv)` prijenosna iz izlaznih, `d6Amp` nadomjesni sklop, `d6Th` sličice za odgovore. Oznake u `D6`, izrazi `D6IF`/`D6GF`. Lekcija `b6Lessons()` (26 slajdova). Vježba JF01–JF75: `j_net`, `j_sec`, `j_crt`, `j_pri` (`q.d4`, `q.mk` = `jnet`/`jsec`/`jout`/`jtr`, koraci u `d6Steps`), `j_gra`, `j_pod`, `j_kar`, `j_for` (MC s `q.aft()`), `j_kk` (postupci AV 13.1–13.4, izvod strmine, sustav dviju jednadžbi). Bez računanja. Zadaci `d6ZGen` (`p` AV 13.1/13.2, `i` AV 13.3, `g` AV 13.4), uz rješenje `#zdiag5` (`zad.c6`, `d6ZDiag`). Formule: U_DSS = U_GS − U_GS0, I_DS = I_DSS·(1 − U_GS/U_GS0)², g_m = −2·I_DSS/U_GS0·(1 − U_GS/U_GS0), μ = r_d·g_m, G_0 = q·μ·N·2a·W/L (prva, treća, četvrta i peta nisu na listu s formulama); p-kanalni: U_GS0 > 0, I_DSS < 0, U_DS < 0. Provjera: 1200 zadataka nezavisnim računom iz slike i teksta, rezultati AV 13 potvrđeni.
  - **`mos3` MOSFET (22. 12. 2026.)** prema skripti (str. 93–117), predavanju i AV 14. Vrsta = `t` ('n' | 'p') i `e` ('ob' obogaćeni | 'os' osiromašeni), napon praga u crtežima `D7U0`. Crteži: `d7Sec(t,{inv:[uz S, uz D, skraćenje], dd, chg, show ⊂ D7S+'dep0'|'dep'+'dim'+'car'+'cur', bias, mark, ghost:'chan'|'side'})` presjek s inverzijskim slojem, `d7Sym(t,e)`/`d7Four()` simboli (isprekidana crta kanala = obogaćeni), `d7Net(t,e,{show ⊂ D7N, ghost})` spoj s naponima, `d7Out(t,e,{show ⊂ D7O, K, cv:[{ov, par, yl}], pts, dot, ghost:'zero'|'lvl'|'reg'})` izlazne karakteristike (ov = |U_GS − U_GS0|, struja `d7I`), `d7Tr(t,e,{U0, Ue, K, neg, pts, ghost:'iss'})` prijenosna (`neg` = osi −U_GS i −I_D kao na AV 14.3), `d7Ax` prazne osi (ghost `u0`, `dir`), `d7Both`, `d7Lin` (MOS otpornik), `d7Th` sličice. Izrazi `D7S1` (zasićenje), `D7TR` (triodno), `D7LN` (linearno). Lekcija `b7Lessons()` (27 slajdova). Vježba MF01–MF83: `m_sec`, `m_crt`, `m_pri` (`q.d4`, `q.mk` = `msec`/`mout`/`mtr`, koraci u `d7Steps`), `m_tip`, `m_pod`, `m_kar`, `m_for` (MC), `m_kk` (postupci AV 14.1, 14.3–14.7 i izvod napona praga). Bez računanja. Zadaci `d7ZGen` (`t` AV 14.1–14.3, `i` AV 14.4, `r` AV 14.5, `w` AV 14.6, `s` AV 14.7), uz rješenje `#zdiag5` (`zad.c7`, `d7ZDiag`). Dogovor: za p-kanalni je K = −μ_p·ε_ox/d_ox·W/L < 0, pa vrijede isti izrazi; zapiranje n: U_GS < U_GS0, p: U_GS > U_GS0 (bez apsolutnih vrijednosti). ε_0 = 8,854·10⁻¹⁴ F/cm, ε_r = 3,82. Provjera: 1500 zadataka nezavisnim računom iz slike i teksta (struja integracijom naboja kanala), rezultati AV 14 potvrđeni.
  - **Priprema za KZ3, probna KZ3 i obavijest (22. 12. 2026.), kao za KZ2** (blok „Priprema za KZ3 i probna KZ3”): `kz3On()` = dan nakon KZ2 (`KZ2D` + 24 h) i `AC4`; od tada bez ranijeg izbora vrijedi KZ3, kartica KZ otvara KZ3, a `kz2Home` se više ne prikazuje. `K3S1`/`K3S2` (svako gradivo je svoja skupina, `K3DEP`: bjf3 nakon bjt3), `kz3State`, `renderKZ3`, stanje `p.kz3={sims,best,stage}`. **Probna KZ3** (`kz3PickTask`, `kz3Start`, `renderKZ3Sim`, 95 min): 1. dioda; 2. 70 % `bjt3` / 30 % `bjf3`; 3. JFET ili MOSFET 50/50; 4. (2 boda) 60 % `bjf3` `h`, 40 % lakši zadatak s drugim FET-om; polja s izborom rade i u probnoj, u pregledu je crtež uz rješenje (`kz3Diag`). **Početna:** `kz3Home` (`#kz3home`; „Stiglo je gradivo za KZ3” s gumbom Prebaci dok KZ3 nije odabran, zatim „Priprema za KZ3”; `Store 'kz3hn'`, `'kz3hd'`, `kz3Sess`) i odbrojavanje (`KZ3D` = četvrtak 28. 1. 2027. u 8:00, datum se mijenja u `const KZ2=…,KZ3=…`, tekst slijedi iz `kz3When()`; `#kzban[data-kz3]`). Preporuka (`zr2`), Zadaci dana (`qKzCur`, `qGroups`, `qZG`, `qZad`) i Dnevni izazov (`CHG3`, `chTopics`) iz gradiva za KZ3. Ljestvica: kartica „Probna KZ3” (`renderBoardKZ3`, RPC `leaderboard_kz3`, SQL `sql/supabase-dodatak-kz3.sql`, u njemu i `leaderboard_total` s gradivima KZ3). Analitika: `anKZG('kz3')`, `anPrep2(L,k)`, stupci, pločice, CSV i detalji studenta za KZ3. Statistika: `ev('kz3',…)`. `kzPick` mijenja i vrstu u Zadacima (prije su Zadaci vraćali stari kolokvij). Probna KZ3 nije otključana svima prije KZ3 (kao `kz2OpenAll`) dok Alen to ne traži. **`KZ3SIM=false` (Alen, 22. 12.): probna KZ3 još nije sastavljena, pa je studenti ne vide** (ni na testu): u KZ → KZ3 piše „još nije dostupno”, nema kartice na Ljestvici, spremnost se računa iz prva dva stadija, u pravilima za KZ3 nema broja zadataka ni trajanja. Administrator radnu verziju otvara gumbom „Isprobaj probnu KZ3” (`kz3SimOk()`). Kad Alen odredi zadatke: prilagodi `kz3PickTask`, bodove i trajanje, pa postavi `KZ3SIM=true` (svi tekstovi za probnu već postoje).
  - **Šalabahter npn i pnp (22. 12. 2026., objavljeno)** (`bjsHtml`, `#bjs`, `BJS`, `BJSK` = bjt3 i bjf3): usporedna tablica (simbol, nosioci, I_E, γ, β*, I_R, I_C, I_B, predznaci, α, β) iznad Lekcije, Vježbe i Zadataka; ubacuje ga MutationObserver ispred `.board` / `.lesson`. Zadano sklopljen; u Vježbi izbor vrijedi do kraja posjeta (`BJS.pr`), u Lekciji i Zadacima se pamti (`Store 'bjso'`). Nema ga u izazovu, ispitu ni probnoj. Na mobitelu je naziv retka iznad dva stupca. List EtR_f2 ima samo npn i I_E bez minusa, zato napomena. Šalabahter KZ2 (`ksh`) je ispod, ne iznad.
  - **Polje s izborom u Zadacima:** `field.ch=[[broj, tekst],…]` (uz `val` = broj) crta `<select>` umjesto upisa (npr. tip tranzistora). `.nb` = tekst bez prijeloma (n-kanalni, JFET-a).

### Razina (Elo) – NE MIJENJATI formulu bez simulacije

```js
pCorrect(s,q) = 1/3 + (2/3)/(1+10^((q-s)/2))
K = max(0.25, 1/sqrt(1+n/6));  d = K*(score - P);  (×0.4 ako je pozitivno i korištene su bojice)
```
U `applyResult(q,correct,usedColors)`. Pitanja se biraju u `pickQuestion` (cilj = razina + boost + 0,8) i `pickEstat`.
**Lekcija:** 21. 10. pokušali smo blažu kaznu, povrat bodova i ×2 za ispravljenu grešku. Simulacija 3.000 studenata pokazala je da tada gotovo svi završe na 9–10 (korelacija sa znanjem pala s 0,94 na 0,14), pa je vraćena stara formula. Svaku promjenu formule prvo simuliraj (`elo` simulacija u Pythonu: studenti s poznatim znanjem, ponavljanje pogrešnih pitanja nakon 5–9 odgovora).
Motivacija ide kroz **tjedne bodove**, **Vježbam bez bodovanja** i **Ponovi moje greške**, ne kroz razinu.
**Težine rastegnute na 1–10 (2. 12. 2026., test):** omotač `qRating` (blok ispred `view='home'`, `QSCALE`, `_qRaw`, `qMapBuild`) pri čitanju linearno preslikava težinu pitanja s [najlakše, najteže] u gradivu na [1, 10]; `qstats` u bazi ostaju izvorni i uče se kao prije, formula se ne mijenja. Razlog: gradiva KZ2 imala su sva pitanja ispod 4 (npr. Kompleksni zapis 0,9–2,6), pa se razina 4 za otključavanje probne teško dosezala. Simulacija (scratchpad `elo_sim.py`, 300–1000 studenata, 60 odgovora, tri pretpostavke o stvarnoj težini): ρ(razina, znanje) 0,90–0,97 (prije 0,84–0,95), razina 4 do 30 odgovora: npr. Kompleksni zapis 8–17 % → 58–88 %, Serijski RLC 7–32 % → 52–78 %; Serija ili paralela i Elektrostatika gotovo bez promjene. Ako su pitanja gradiva zaista lagana, dobri studenti brže dođu do 9–10.

### Zadaci s brojevima (`view='zad'`)

Vrste (`Z.type`): `nab` (naboji, podvrste `ZKINDS.nab`: jedan, ploce, pravac2, pravac3, kut, kvadrat, rad), `capu` (kondenzatori), `ruk`, `cap`, `ui` (struje i naponi), `kont`, `cvor`, `thev`, `nort`, `pril` (prilagođenje po snazi), `mag`. Redoslijed u izborniku prati nastavu: … Teoremi, Prilagođenje, **Magnetsko polje zadnje**. `goZad(type)` otvara vrstu. Bodovanje: točno iz prvog pokušaja puni bodovi, iz drugog pola, uz „Prikaži rješenje” prije predaje 0.

### Lekcije

`LESSONS[module]` = niz slajdova `{svg,t,h}`, `lstep[module]` = trenutni slajd, `lessonX` za posebne lekcije.

---

## 7. Funkcionalnosti (gdje je što)

- **Početna (`renderHome`):** pozdrav, „Što je novo” (istaknuto dok nije pročitano), obavijest o rezultatima KZ1, niz dana, kartica KZ1, ukupna razina, **Preporuka za danas**, **Dnevni izazov** (`#chbox`), **Zadaci dana** (`#qbox`), **Gradiva** s prstenovima napretka (`ringParts`, `ringSvg`: plavo lekcija, zeleno vježba, narančasto zadaci).
- **KZ1 (`view='kz'`, `renderKZ`):** stadiji pripreme (`KZS1`, `KZS2`), spremnost, **Probna KZ1** (4 zadatka, raspodjela u `kzPickTask`; u 2. zadatku od 2. 12. smjerovi su zadani: konturne struje ucrtane, tražene struje imaju crvenu strelicu `metSvg(…,{req})`, `z.dir`, upisuju se s predznakom, naponi kao iznos), pregled, „Moji bodovi” (`grCalc`, `grHtml`; vidljivo tek kad je `KZRES.kz1=true` ili na testu). `KZRES={kz1,kz2,kz3}`, `KZRES_URL` za tablicu rezultata (obavijest `#grhome` na Početnoj i tekst `grWhere` prate `grKz()`: KZ2 kad je `KZRES.kz2` true, na testu uvijek; studentu se prikazuje dok nije upisao bodove te KZ) – postavi na true tek kad Alen kaže da su rezultati objavljeni.
- **Dnevni izazov (`ch*`):** na poslužitelju se sprema set od **10** pitanja (`daily_set` zahtijeva točno 10!), a izazov koristi **prvih 5** (`CH.qs=I.qids.slice(0,5)`). Bodovi: najviše 10 (po pitanju 2; jedan odgovor: −0,2 za svakih započetih 5 s, najmanje 0,2; zadaci s koracima: −0,7 po pogrešci). Prvi pokušaj ide na ljestvicu i u tjedne bodove; je li prvi, provjerava se prema ljestvici na poslužitelju (`chMine`). Biranje: `chTopics` (gradiva aktivna u 7 dana), `chBuild` (teža pitanja; metode ≤ 12 koraka, Ukupni otpor samo `KS`/`AB`). Traka `#chbar` na vrhu, automatski prijelaz (1,5 s točno / 3 s netočno), „Preskoči”, rezultat s „Zašto”. Kartica na Početnoj pamti današnji izazov (`Store 'chc'`). Ljestvica: kartica „Dnevni izazov” s izborom dana (`chDays`, od 21. 10. 2026.).
- **Zadaci dana (`qMake`, `qTick`, `qHtml`):** miks, slabije gradivo, manje vježbano, zadatak s brojevima; bonus `QB=5` tjednih bodova.
- **Tjedni bodovi (`gWeek`, `wkFactor`):** manje bodova na razinama 7+ i 9+; tjedni vrh = top 10 % (`week_medals`).
- **Javni profil (`showProfile`, klik na nadimak):** razine po gradivima u dva dijela, KZ1 (`estat…mag`) i KZ2 (`KZMODS.kz2`); RPC `public_profile` vraća sve razine, pa za nova gradiva ne treba SQL.
- **Ljestvica (`view='board'`, `boardAll`):** `false` = gradivo, `true` = ukupno, `'week'`, `'daily'`, `'streak'` (Redovitost, zadnja kartica), `'zad'`, `'kz'`. „Tvoja mjesta” sa zlatom/srebrom/broncom.
- **Što je novo:** `NEWS` (trenutna verzija **0.20**, `NEWS_ID='n2026-11-27'`, sadržaj `NEWS_020` u bloku ispred `view='home'`), `NEWSOLD['0.10'…'0.19']` (prozori starijih verzija), `NEWSV`, `VERS` (popis verzija u „O aplikaciji”, gumb „Prikaži novosti ove verzije”), `newsOpen(ver)`, `newsGo(code)` za gumbe „Isprobaj” (`p:<module>:<type>`, `z:<type>`, `l:<module>`, `v:<view>`, `tour`). Nova verzija = novi `NEWS_ID` + novi sadržaj `NEWS` + prethodni `NEWS` premjesti u `NEWSOLD` + redak u `VERS` + oznaka trenutne verzije u `newsOpen` i `ev('novosti',…)` + sažetak u `#nwbox` + `VSHORT` u prezentacija.html. **Samo kad Alen to traži.**
- **Ankete:** `fbSurvey('100')` nakon 100 riješenih, `fbSurvey('kz')` nakon prve probne, `gSurvey(topic)` nakon 100 pitanja iz gradiva; nikad dvije unutar 30 min (`SV_GAP`); ne tijekom izazova/KZ/testa. Pregled za administratora: Nastavnik → Povratne → „Isprobaj anketu” (`svPreview`, ništa se ne šalje).
- **Vježbam bez bodovanja / Ponovi moje greške:** `p.freeMode`, `ERRQ`, `freeOn()`; omotač `applyResult` sprema snimku profila i vraća je (razina se ne mijenja), ali se broje `freeN` i tjedni bodovi; odgovor se u bazu sprema s `mode='slobodno'`, `help=true` (ne utječe na težinu pitanja). Pogrešna pitanja se i dalje vraćaju u običnoj vježbi.
- **Povećanje slika:** gumb ⤢ na svakom `.schem` (`zoomOpen`), +/−, dva prsta, zatvaranje klikom pored ili Esc.
- **Animacije:** `<style id="anim">` + skripta na kraju; poštuje `prefers-reduced-motion`.
- **Statistika korištenja (`ev(feature,action,detail,once)`):** RPC `event_log`; administrator vidi Analitika → „Korištenje funkcija” (`anFunLoad`, `FEVN`, `FEVA`, `fevDet`). Bilježi: zadaci dana, izazov, ljestvica, preporuka, KZ1, novosti, bez bodovanja, greške, povećanje, lekcije.
- **Analitika (`renderAn`, async):** kartice Pregled i studenti / Priprema za KZ: tko je spreman, gdje zapinju (izbor KZ1/KZ2 `anKz`, `anPrep2` za KZ2, tablica po studentima „što fali do probne” `anReadyTab`, `anMiss`) / Cijela grupa / Korištenje funkcija; KZ2 u `anRow` (`S2`, `stage2`, `ready2`, `best2`, `sims2`), stupci KZ2 u tablici studenata i CSV-u; u detaljima studenta kartica Priprema za KZ2 (`anStageHtml`), razine i zadaci grupirani KZ1/KZ2; filtri kolegij, aktivni, riješeno barem; CSV i potpuni anonimizirani izvoz (`admin_export`).
- **Povratne:** poruke, prijave grešaka, pitanja nastavniku, ankete (`svShowR` prikazuje predanu anketu). Nastavnik može odgovoriti na sve, i na ankete (`feedback_reply(…, p_public)`, `fbReplyBox`). Odgovor uvijek stiže pošiljatelju na Napredak (Moja pitanja i prijave, `my_questions`), i kod anonimnih poruka: baza uz njih sprema skrivenu vezu `feedback.owner_id` koju `feedback_list` nikad ne vraća (samo `linked`); vrijedi i za ankete. Uz odgovor na anonimnu poruku ili anketu student vidi napomenu da nastavnik nije mogao vidjeti tko je to poslao. Kvačica „Prikaži odgovor i svima” (`public_reply`) prikazuje odgovor bez teksta poruke uz zadatak (`#pubr`, sklopljeno) ili na Napretku (`public_replies`). Starije anonimne poruke bez veze imaju samo javni odgovor.
- **Upisani bodovi KZ (nastavnik):** Analitika → kartica „Upisani bodovi KZ” (`anSec='bod'`, `anGrLoad`, omotač `renderAn`), RPC `admin_grades` (nadimak + `state.grades`, bez administratora); sortiranje klikom na zaglavlje, prosjeci po KZ, status prema pravilima iz `grCalc` (`anGrStatus`). Isti bodovi i status vide se i u detaljima studenta (`#angrst`, omotač `renderAnStudent`, iz `state.grades` koje vraća `admin_students`).
- **Šalabahter Ż i Ẏ (`ksh*`):** na vrhu Vježbe i Lekcije gradiva `akom` (ubacuje ga MutationObserver ispred `.board` / `.lesson`, ne u izazovu ni ispitu), može se sakriti (`Store 'ksho'`). Sadržaj u `KSHD`. Izgled: usporedna tablica (`ksh1`) s objašnjenjem na dodir (`kshBox`).
- **Uskrsno jaje:** postoji, ne otkrivaj u tekstovima kako se pronalazi.
- **Prezentacija za nastavnike (`prezentacija.html`):** otvara se poveznicom „Prezentacija o aplikaciji” na dnu „O aplikaciji” (`#prezlink`, omotač `renderHelp`), a administrator je može otvoriti i s 5 brzih klikova (razmak < 0,8 s) na naslov prozora „Novosti u verziji 0.10” (`prezN`). Slajdovi 1920×1080 skalirani, tipke ←/→/razmak/PgUp/PgDn, F, T, `#broj` u adresi; ulomci `.f` otkrivaju se redom. Pločice s `data-live` (slajdovi 9, 10, 12, 13) otvaraju pravu aplikaciju (`index.html`) u prozoru `#live` preko `newsGo(kod)`; Slajd 8 se crta sam (`render8`): broj dana od 7. 10., verzije iz `VERS` žive aplikacije (kratki opisi u `VSHORT`), izmjene po danu s GitHub API-ja (spremaju se u localStorage, rezerva `CM8`), nakon 35 dana stupci po tjednu. Datumi i stupci otvaraju snimke iz `prezentacija/verzije/` (popis `SNAP`); **pri svakoj objavi dodaj snimku tog dana** (bez baze, brojača i Supabase skripte, prefiks `cvoriste-vDD:`) i datum u `SNAP`. Rezervirana mjesta `[BROJKA…]`, `[PODATAK IZ ANALITIKE]`, `[SNIMKA…]` (klasa `.ph`) Alen popunjava sam.

---

## 8. Baza (Supabase)

- Projekt: Alenov Supabase (adresa i javni ključ su u HTML-u). Promjene radi isključivo kroz SQL datoteke koje Alen pokreće.
- Tablice: `profiles` (nick, pin hash, token, state jsonb, full_name, show_name, course…), `answers` (qid, topic, score, used_help, mode: `vjezba`/`ispit`/`zadaci`/`slobodno`), `qstats`, `feedback`, `feedback_rl`, `admins`, `week_scores`, `daily_challenge`, `daily_results`, `easter_egg`, `feature_events`.
- Glavne RPC: `register`, `login`, `resume`, `get_me`, `save_state`, `record_answer`, `rename_nick`, `delete_profile`, `public_profile`, `leaderboard*`, `stats*`, `week_*`, `daily_*`, `feedback_*`, `is_admin`, `admin_*`, `event_log`, `topic_recent`, `egg_*`.
- **Pravila za novi SQL:** `create table if not exists`, `create or replace function` (ako se mijenja povratni tip: prvo `drop function if exists …(tipovi)`), RLS uključen, `revoke all` na tablici, `grant execute … to anon, authenticated` na funkciji, admin provjera gdje treba, ograničenja količine (rate limit) za upise iz klijenta. Provjeri na lokalnom Postgresu ako ga imaš.
- **Ukupna ljestvica** (`leaderboard_total`) mora brojati ista gradiva kao `overall(p)` u aplikaciji: `serpar, ruk, estat, kont, cvor, thev, nort, mag` (+ `freeN` u „Riješeno”).
- Supabase 30. 10. 2026. prestaje automatski davati Data API pristup novim tablicama – nama ne smeta jer klijent ne čita tablice izravno (nema `.from()`), samo RPC.

---

## 9. Testiranje (obavezno prije predaje)

Na testu je dolje lijevo traka **„Novo u testu”**: stavke `[datum, naslov, opis, radnja, samo admin]`, složene po datumima (najnoviji otvoren, ostali sklopljeni, na mobitelu cijela traka zadano sklopljena). Za svaku novu mogućnost dodaj stavku s današnjim datumom na vrh.

Playwright s Chromiumom, Supabase se **mocka** (klijent ne smije dirati pravu bazu):

```js
const {chromium}=require('playwright');(async()=>{const b=await chromium.launch();
const p=await b.newPage({viewport:{width:1280,height:900},colorScheme:'dark'});const errs=[];p.on('pageerror',e=>errs.push(e.message));
await p.route(/fonts|zgo/,r=>r.abort());
await p.route('**/supabase.min.js',r=>r.fulfill({contentType:'text/javascript',body:`window.supabase={createClient:()=>({rpc:async(n,a)=>{
  if(n==='register')return{data:[{token:'t',nick:a.p_nick,state:{course:'etr',tourOffered:true,seenIntro:true}}]};
  if(n==='is_admin')return{data:false};
  return{data:[]}}})}`}));
await p.goto('file://'+process.cwd()+'/test.html');await p.waitForTimeout(800);
await p.fill('#nick','Tst');await p.fill('#pin','1111');await p.click('#reg');await p.waitForTimeout(800);
await p.evaluate(()=>{const P=prof();P.course='etr';P.tourOffered=true;P.newsSeen=NEWS_ID;document.querySelectorAll('#fbm,#tourask').forEach(x=>x.remove());view='home';render()});
// … provjere …
console.log(errs);await b.close()})();
```

- Prije klikanja ukloni prekrivače `#fbm` i `#tourask` (vodič, izbor kolegija, ankete).
- Greška „Cannot read properties of undefined (reading 'estat')” javlja se samo s mockom – zanemari.
- Provjeri i **ulogu studenta** (`is_admin` → false): administratorski gumbi se ne smiju vidjeti.
- Provjeri **mobitel 390×844** (`document.documentElement.scrollWidth` ≤ 390) i **svijetlu i tamnu temu**; snimi zaslon i pogledaj ga.
- Za generirana pitanja provjeri sva automatski (npr. svaki zadatak s trikom riješi algoritmom do kraja bez greške; svako pitanje iz Elektrostatike: odgovor = izračun, crtež i objašnjenje bez greške).
- Za SQL: lokalni Postgres ako postoji, inače barem pažljivo pregledaj i navedi Alenu očekivani rezultat („Success. No rows returned”).

---

## 10. Česte zamke (naučeno)

- `daily_set` u bazi prima **točno 10** pitanja – izazov zato šalje 10, a koristi 5.
- `CHinfo` se ne pamti kad je izazov bio nedostupan (`off`), inače bi do kraja posjeta pisalo „nije dostupan”.
- Rezultati izazova po starom bodovanju (do 100) prikazuju se podijeljeni s 10.
- `estat`: odgovor mora biti točno jedan od 8 smjerova ili „ostaje” (`dirOf` vraća null inače); za doprinos koji nije pod 45° objašnjenje kaže „koso, približno …” (`dirNear`).
- Pri dodavanju pitanja u postojeće banke ne mijenjaj stare id-jeve (statistika i `p.wrong` ih koriste) – nova idu na kraj.
- `renderRuk` za vrste iz `RKTR` ne smije ići u `renderRukMC`.
- Pri ponovnom renderu `main` nestaju elementi dodani izvana – zato se dodaju iz MutationObservera.
- Tekst „+0,0” uz razinu nije greška: Elo daje male promjene za laka pitanja.
- `boardAll`: `false`/`true` nisu stringovi.

---

## 11. Sadržaj i nazivlje

Pitanja i zadaci prate predavanja (EtRpred) i auditorne vježbe (ETR_AV) kolegija: iste oznake (E, R₁, E_T, R_T, U_AB, μ₀, μᵣ…), „priključnice A i B”, „prazni hod”, „kratki spoj”, „ugasiti izvore (naponski → kratki spoj, strujni → prekid)”, „prilagođenje po snazi”. U magnetskom polju uvijek je zadan μᵣ (u zraku μᵣ = 1). Brojevi s decimalnim zarezom.
