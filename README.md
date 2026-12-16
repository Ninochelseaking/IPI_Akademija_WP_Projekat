# IPI_Akademija_WP_Projekat
Prvi projekat iz nastavnog predmeta Web Programiranje

**Autor:** Nino Jovanović

## Opis projekta

Web portal je izrađen korištenjem HTML, CSS i JavaScript-a u zajedničkoj tamnoj temi. Sastoji se od informativnih stranica o akademiji i studijskim programima, kontakt stranice, te interaktivne sekcije **Student Fun Zone** sa šest web aplikacija.

## Stranice i funkcionalnosti

### Informativni dio
* **Početna (index.html)**: Uvod o IPI Akademiji Tuzla i brzi pregled svih stranica u Student Fun Zone sekciji.
* **Trogodišnji studij (trogodisnji.html)**: Informacije o smjerovima Informacione tehnologije, Tržišne komunikacije i Savremeno poslovanje i informatički menadžment.
* **Četverogodišnji studij (cetverogodisnji.html)**: Informacije o smjeru Informatika i računarstvo.
* **Kontakt (kontakt.html)**: Kontakt podaci akademije i kontakt forma.

### Student Fun Zone
* **Bingo (bingo.html)**: Interaktivna studentska bingo kartica sa označavanjem polja i izvozom u PDF.
* **Kviz (kviz.html)**: Kviz znanja iz web programiranja sa automatskim bodovanjem i prikazom rezultata.
* **Whiteboard (whiteboard.html)**: Ploča za crtanje sa odabirom boje, debljine četke, brisanjem, čišćenjem ploče, izvozom u PNG i PDF te slanjem putem e-maila.
* **Visual Board (visualboard.html)**: Ploča za dodavanje i povlačenje sticky notes, citata i slika (drag-and-drop), brisanje elemenata, čuvanje stanja u localStorage, izvoz u PDF i slanje putem e-maila.
* **Kanban Board (kanban.html)**: Upravljanje zadacima kroz kolone (To Do, In Progress, Done) uz drag-and-drop, modale za dodavanje i čišćenje, izvoz u PNG i PDF te slanje putem e-maila.
* **Akvarijum (akvarijum.html)**: Interaktivni akvarijum sa sljedećim mogućnostima:
  * Odabir i dodavanje 6 vrsta riba raspoređenih u 3 zone staništa (površina, sredina, dno) i 7 vrsta dekoracija/biljaka.
  * Davanje vlastitog imena svakoj ribi prije ubacivanja u akvarijum.
  * Drag-and-drop pomjeranje i pojedinačno brisanje elemenata.
  * Promjena boje vode i boje pijeska na dnu.
  * Automatsko plivanje riba, mjehurići, sortiranje riba u njihove zone staništa i hranjenje riba sa prikazom uhranjenosti (pada 1% svake 2 sekunde, vraća se na 100% hranjenjem).
  * Opcija pražnjenja i ponovnog punjenja akvarijuma (prikaz praznog staklenog akvarijuma).
  * Čuvanje i učitavanje stanja preko localStorage, izvoz u PNG i PDF te slanje putem e-maila.

## Struktura projekta

├── index.html
├── trogodisnji.html
├── cetverogodisnji.html
├── kontakt.html
├── bingo.html
├── kviz.html
├── whiteboard.html
├── visualboard.html
├── kanban.html
├── akvarijum.html
├── css/
│   └── style.css
├── slike/
│   ├── akvarijum/       # Slike riba i dekoracija
│   └── ...              # Logo, slike za stranice, marker i Vision Board
└── README.md

## Pokretanje i korištenje

Projekat ne zahtijeva instalaciju dodatnih paketa niti lokalni server.

1. Preuzmite ili klonirajte repozitorij:
   git clone https://github.com/Ninochelseaking/IPI_Akademija_WP_Projekat.git
2. Otvorite fajl index.html u bilo kojem modernom web pretraživaču (Chrome, Firefox, Edge).
3. Za izvoz u PNG i PDF potrebna je internet konekcija zbog učitavanja html2canvas i html2pdf.js biblioteka.

## Korištene tehnologije i biblioteke

* **HTML, CSS, JavaScript**
* **Web Storage API (localStorage)**: lokalno čuvanje stanja za Visual Board i Akvarijum
* **[html2canvas](https://html2canvas.hertzen.com/)**: izvoz elemenata stranice u PNG format
* **[html2pdf.js](https://ekoopmans.github.io/html2pdf.js/)**: izvoz sadržaja u PDF format

## Izvori resursa

### Slike sa stranice IPI Akademije i vježbi
* Logo i fotografija studenata IPI Akademije: https://ipi-akademija.ba/
* Kursor markera za Whiteboard (marker.png): Materijali sa vježbi iz predmeta Web programiranje (IPI Akademija Tuzla)
* Ostale PNG slike i ikonice (princ, rick, dumbledore, društvene mreže, staklo, Vision Board): https://www.pngegg.com/

### Ikonice za Akvarijum (Flaticon)
* Sjekirica (Hatchetfish): Hatchetfish icons created by Smashicons - Flaticon(https://www.flaticon.com/free-icons/hatchetfish)
* Riba leptir (Butterflyfish): Fish icons created by Magnific - Flaticon(https://www.flaticon.com/free-icons/fish)
* Skalar (Angelfish): Angelfish icons created by BabyCorn - Flaticon(https://www.flaticon.com/free-icons/angelfish)
* Diskus (Discus): Discus icons created by Icongeek26 - Flaticon(https://www.flaticon.com/free-icons/discus)
* Som (Catfish): Catfish icons created by Magnific - Flaticon(https://www.flaticon.com/free-icons/catfish)
* Botija (Clown loach): Clown loach icons created by Phoebeicons - Flaticon(https://www.flaticon.com/free-icons/clown-loach)
* Moai kip: Moai icons created by Magnific - Flaticon(https://www.flaticon.com/free-icons/moai)
* Piratski brod: Pirate icons created by Smashicons - Flaticon(https://www.flaticon.com/free-icons/pirate)
* Amfora: Amphora icons created by Magnific - Flaticon(https://www.flaticon.com/free-icons/amphora)
* Ronioc: Diver icons created by BZZRINCANTATION - Flaticon(https://www.flaticon.com/free-icons/diver)
* Kamen: Grass icons created by Agung Rama - Flaticon(https://www.flaticon.com/free-icons/grass)
* Vodena trava 1: Seaweed icons created by Vectors Market - Flaticon(https://www.flaticon.com/free-icons/seaweed)
* Vodena trava 2: Seaweed icons created by dDara - Flaticon(https://www.flaticon.com/free-icons/seaweed)