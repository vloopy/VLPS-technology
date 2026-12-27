# VLPS: Gaussian Splatting live pe telefon cu trei camere, în fuziune live cu un PC

**vloop lab project scan** · de Valeriu Petrut Viasu (vloop), România · contact: viasupetrut@gmail.com
Descriere tehnică publică, publicată prima dată pe 21 decembrie 2026 · [English](README.md) · [Pagina web](https://vloopy.github.io/VLPS-technology/)

VLPS este o aplicație Android ([public pe Google Play](https://play.google.com/store/apps/details?id=ro.vloopy.vlps) din 26 decembrie 2026) care scanează lumea
într-o scenă 3D Gaussian Splatting în timp real, pe telefon, peste imaginea camerei (AR), și apoi face din
scan un instrument audiovizual cu care te joci. Un program-pereche pentru Windows, **VLPS Trainer**,
antrenează scanul la calitate mare pe o placă NVIDIA și, în timpul scanării, lucrează **live împreună cu
telefonul**.

Pagina descrie cum funcționează, ca abordarea și data ei să fie publice. Nu conține cod sursă; aplicația și
codul ei rămân ale autorului.

**Video-uri** (scanuri reale ca FILM SCAN, făcute de VLPS Trainer: sus, harta în care sosesc punctele fiecărei camere; jos, ce a văzut telefonul):
[prin supermarket](docs/film-scan.mp4) (cu sunet) · [un magazin mic](docs/film-shop.mp4) · [pe stradă, punctele tele departe în față](docs/film-street.mp4)

[![FILM SCAN](docs/film-scan.jpg)](docs/film-scan.mp4)

---

## 1. Trei camere din spate care lucrează deodată, în timpul tracking-ului AR

Pe telefoanele cu mai multe camere în spate, o aplicație folosește de obicei una singură cât timp rulează
tracking-ul AR. VLPS le folosește **pe toate trei** în timpul scanării (modul „Take a walk”), fiecare cu
treaba ei:

| Camera | Treaba ei |
|---|---|
| **Principala (1×)** | Rulează ARCore: poziția și direcția telefonului în fiecare clipă (poză 6-DoF), plus adâncimea măsurată și culoarea pentru tot ce e la câțiva metri. |
| **Ultrawide (0.6×)** | Vede mult în stânga și în dreapta imaginii principale, așa că intră în scan și ce e pe lângă drum. Imaginea ei e îndreptată (distorsiunea lentilei corectată, cu varianta de corecție aleasă printr-un test A/B automat al potrivirii cu imaginea principală) și așezată pe geometria camerei principale, deci pixelii ei primesc poziții de la ARCore. |
| **Tele (3×)** | Vede treimea din mijloc de trei ori mai mare: lucrurile îndepărtate au de trei ori mai mulți pixeli. Ajunge la zeci de metri în față (până la ~30 m și mai departe). |

La fiecare cadru-cheie telefonul face câte o poză cu fiecare cameră, **una după alta, pe un singur fir de AI
comun**, ca cele trei să nu se bată niciodată pe același hardware în aceeași clipă. Cadrele ultrawide și
tele sunt legate de poza ARCore a celui mai apropiat cadru principal prin marcajele de timp și prin poziția
lor fixă pe corpul telefonului.

## 2. Adâncime departe de pe un telefon: semințe AI, apoi triangulare de-a lungul drumului

Senzorul de adâncime al telefonului (sau adâncimea ARCore) se oprește la câțiva metri. VLPS ia geometria
de departe de la tele:

1. **Adâncime AI dintr-o singură poză, ca semințe.** O rețea de adâncime (Depth Anything V2, pe NPU / GPU /
   CPU-ul telefonului) rulează pe poza tele. Rezultatul e folosit doar unde modelul încă deosebește
   distanțele; punctele astea sunt marcate *provizorii* și colorate puțin altfel până sunt confirmate.
2. **Triangulare tele–tele.** Pe măsură ce mergi, același detaliu îndepărtat e văzut de tele din două
   locuri diferite ale drumului. Cele două raze se intersectează și punctul e pus unde se întâlnesc: o
   distanță *măsurată*, nu ghicită (la 20 m, cu 1 m între poze, eroarea e de vreo 10 cm). Punctele
   triangulate le fixează pe cele provizorii din jur; cele provizorii sunt trase pe măsurători pe măsură ce
   acestea vin și sunt rafinate pe măsură ce te apropii.
3. **Solul, pe sectoare.** Spațiul din jur e împărțit în sectoare unghiulare; pentru fiecare se află
   înălțimea solului, acceptată doar după ce e găsită de trei ori la rând la aceeași înălțime. Punctele de
   departe care cad lângă el sunt lipite pe el, iar când solul unui sector se corectează, punctele lipite
   înainte se mută odată cu el (fără „terase” pe terenul plat îndepărtat).

## 3. Memorie pe drum: mergi oricât

În memorie rămâne doar ce e în jurul tău. Ce lași în urmă dincolo de o distanță stabilită *de-a lungul
drumului parcurs* (nu o sferă în jurul camerei) e scris pe disc în pachete mici legate de puncte ale
drumului, câte puțin, ca să nu scadă fluiditatea, și revine când te întorci lângă acea parte a drumului.
Scanuri de orice lungime încap pe un telefon.

## 4. Fuziune live: telefonul și un PC scanează împreună (PC FUSION)

În timpul scanării, telefonul se conectează la VLPS Trainer pe un PC (cablu USB printr-un port invers, sau
Wi-Fi / hotspot), prin TLS cu certificatul fixat la împerechere. PC-ul devine un al doilea creier al
scanului:

- **Ce trimite telefonul, pe fiecare cameră.** Pentru fiecare din cele trei camere: poza, poziția ei (de la
  ARCore), o grilă de raze de vedere pentru acea lentilă (ca PC-ul să nu aibă nevoie de modelul lentilei) și
  adâncimea măsurată, rară, a telefonului pentru acea vedere, ca *indiciu* (prompt). Poza camerei
  principale pleacă micșorată pentru adâncime; ultrawide și tele după nevoie.
- **Ce face PC-ul.**
  - *Adâncime metrică fină* pentru toate cele trei camere, cu un model de adâncime ghidat de indiciu
    (Prompt Depth Anything), unde adâncimea măsurată de telefon ancorează rezultatul rețelei în metri reali.
  - *Triangulare* între camere și în timp (potrivire de detalii între vederi luate la câteva secunde și
    0,12–4 m distanță).
  - *Corectarea drumului:* o derivă lentă a drumului telefonului e măsurată față de geometria triangulată și
    o mică deplasare e trimisă înapoi; telefonul o include în poziția lui, ca punctele noi să cadă unde
    trebuie.
- **Ce se întoarce.** Grile de adâncime și puncte pe fiecare cameră, cu semne care spun care sunt măsurate,
  triangulate sau doar estimate. Telefonul le desenează imediat în scanul live.
- **Modul greu.** Când mergi repede sau telefonul se încălzește, telefonul nu mai umple singur golurile și
  le lasă PC-ului: telefonul doar măsoară, urmărește și trimite; PC-ul întoarce doar celulele pe care ARCore
  nu le-a măsurat.
- **Date curate pentru antrenare.** Punctele doar *estimate* de PC se văd pe telefon, dar nu intră în
  pachetul de antrenare; antrenarea pornește doar din puncte măsurate și triangulate.
- **Full HD direct pe PC.** Pozele cadrelor-cheie la rezoluție întreagă merg direct pe PC în timpul
  scanării (pe telefon rămâne o copie la jumătate); când vine pachetul scanului, PC-ul pune pozele mari în
  locul lor și recalculează parametrii camerei, așa că antrenarea vede tot detaliul fără să umple telefonul.

## 5. Antrenarea și filmul scanului (VLPS Trainer)

PC-ul antrenează scanul în splaturi Gaussian de calitate mare pe placa video (gsplat), pornind de la
punctele și cadrele telefonului. În timpul scanării telefonul scrie un **jurnal al punctelor**: fiecare
lot de puncte cu ora lui, poziția camerei și *sursa care l-a făcut* (principala măsurat, principala umplut
de AI, ultrawide, tele, adâncime fină PC, triangulare PC). Din el Trainer-ul face **FILM SCAN**: un film
vertical în care, sus, o hartă axonometrică arată punctele zburând din camera care le-a făcut și
așezându-se, apoi devenind splaturi, iar jos pozele cadrelor interpolate prin flux optic, cu sunet.

## 6. Scanul ca instrument (Joacă)

După scanare, scanul devine milioane de particule cu fizică, mișcate prin atingere (până la 3 milioane, cu
eliminarea celulelor nevăzute și nivel de detaliu). Atingerea unui punct cântă o notă din culoarea lui, din
locul lui în spațiu (sunet spațial); fiecare stil vizual are sintetizatorul lui; beat-urile și arpegiatorul
merg în aceeași tonalitate; culorile pot lua nuanțe din paleta instrumentului ales.

## 7. Un singur build pentru orice telefon

AI-ul rulează printr-un singur motor care alege NPU-ul telefonului (Snapdragon, MediaTek, Google Tensor…),
altfel GPU-ul, altfel procesorul. Scanarea își adaptează ritmul și camerele folosite la ce poate telefonul.

---

### Cronologie (2026)

| Data | Etapă |
|---|---|
| începutul lui decembrie | VLPS (atunci „Splatter”): scanare Gaussian splat live în AR pe telefon, modul Joacă |
| 14 decembrie | „Take a walk”: scanare din mers; principala + ultrawide lângă ARCore, confirmat pe telefon |
| 14–15 decembrie | Tele 3× adăugat: toate cele trei camere din spate deodată în timpul scanării |
| 16–18 decembrie | Adâncime departe din tele: semințe AI, triangulare tele–tele pe drum, sol pe sectoare |
| 18 decembrie | Un singur build adaptiv pentru orice telefon (NPU / GPU / CPU) |
| 19–21 decembrie | PC FUSION: scanare live telefon–PC, cadre Full HD pe PC, FILM SCAN |
| 21 decembrie | Versiunea 452 cu PC FUSION pregătită pentru testarea închisă pe Google Play; descrierea de față publicată |
| 26 decembrie | Versiunea 1.2 publică pe Google Play |

### Diagrame

![Cele trei camere](docs/cameras.svg)
![Fuziunea live](docs/fusion.svg)
![Triangularea tele pe drum](docs/triangulation.svg)

---

© 2026 Valeriu Petrut Viasu (vloop). Toate drepturile rezervate. Textul și diagramele sunt publicate ca
descriere publică a lucrării și a datei ei; nu se acordă nicio licență pentru software.
Componentele terțe numite (ARCore, Depth Anything V2, Prompt Depth Anything, gsplat, LiteRT) aparțin
autorilor lor și sunt folosite sub licențele lor.
