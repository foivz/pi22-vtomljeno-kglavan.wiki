
# 1. Specifikacija korisničkih zahtjeva

Oznaka | Naziv | Kratki opis       
------ | ----- | ------------------ 
F01    | Stvaranje korisnika & prijava korisnika       | Otvaranjem aplikacije dobiva se izbor stvaranja novog profila ili prijave u postojeći, odabirom prijave u postojeći račun dobiva se forma "Login-a"                
F02    | Izbor & pregled proizvoda  | Korisnik odnosno kupac dobiva uvid u različite odjevne artikle  koji su naravno različitih veličina, cijena 
F03    | Naručivanje artikala       | kupac može naručiti odabrani artikl, a za isti mu se generira generic račun 
F04    | Uvid u stanje zaliha i naručivanje artikala | S administratorove strane moguć je uvid u stanje zaliha, kojima se raspolaže za slaganje konačnih proizvoda, moguća je narudžba artikala kako bi se popunile zalihe                                                                       
F05    | Stvaranje / brisanje / promjena artikala | S administratorove strane moguće je ažurirati artikle                               
F06    | Komentari | Kupac može ostaviti komentar na artikl za druge kupce kako bi mogli isti pročitati i dobiti više stvarnih informacija 

# 2. Specifikacija proizvodnog dizajna
Chic Boutique aplikacija je Kritiq Teama koja u svom djelovanju rješava dva problema! 
Prvi problem jest problem Kupca! Chic Boutique rješava problem na način da nudi odjevne artikle (majice, hlače, haljine, obuću) iz baze u cloudu pri čijem ažuriranju dinamički se ažuriraju i podaci u aplikaciji. Omogućeno mu je registriranje, prijava, a tek onda pregled (sortiranje, filtriranje, pretraga) odjevnih artikala, mogućnost odabira veličine i količine za odabrani artikl te pregled košarice čiji sadržaj kupuje kartičnim plaćanjem!
Drugi problem jest problem Administratora! Chich Boutique rješava problem na način da nudi odjevne artikle (majice, hlače, haljine, obuću) iz baze u cloudu kojemu administrator ima direktni pristup kroz aplikaciju. Chic Boutique omogućuje stalan pregled trenutnog stanja zaliha (svih artikala u bazi, odnosno skladištu), a administratoru je omogućeno da skladištem u potpunosti upravlja. Chic Boutique to rješava na način da omogućuje ažuriranje bilo kojeg artikla (promjena njegovog naziva, cijene, količine za određenu veličinu itd.), brisanje nekog artikla u potpunosti te uvođenje potpuno novog odjevnog artikla u bazu putem rečene aplikacije!

## 2.1 Uvod 
U projektu Chic Boutiquea, razvijali smo aplikacijsko rješenje za odgovornu za dinamičnu manipulaciju odjevnim artiklima od strane kupce i od strane administratora. Manipulacija od strane kupca sadržava sljedeće: registraciju / prijavu (unosom ispravnih vjerodajnica), dinamični prikaz svih odjevnih artikala te mogućnost sortiranja istih prema cijeni (ulazno i silazno), pretrazi (prema ključnim riječima) ili filtriranju (prema zadanim parametrima), jednom izabran artikl kupac vidi u detaljnom prikazu (gdje su prikazane svi njegovi detalji) te ima mogućnost dodjele istog u košaricu (prije čega mu je omogućen izbor veličine i količine za navedeni artikl). Jednom dodani artikli nalaze se u košarici koju kupac može pregledati te manipulirati (obrisati stavku, kompletno isprazniti ili nastaviti s kupnjom) pri čemu konstantno ima uvid u trenutnu cijenu cjelokupne košarice. Narudžba od strane kupca riješena je kartičnim plaćanjem. Plaćanje se sprovodi kroz zasebni outsourced API Braintree Gatewaya. Nakon uspješne kupnje kupac zaprima račun u obliku pdf-a u kojemu su navedeni podaci kao njegovo korisničko ime, ukupno plaćena suma te tablični prikaz plaćenih artikala. Uz sve ovo kupcu je također omogućen pregled komentara ostavljene od ostalih kupaca na odjevne artikle te mu je omogućena ista funkcionalnost čime se doprinosi kvaliteti CRM-a!
Nadalje manipulacija od strane administratora sadržava sljedeće: prijavu (unosom ispravnih vjerodajnica), dinamični prikaz svih odjevnih artikala te mogućnost brisanja željenog iz baze ili stvaranje potpuno novog, unosom svih potrebnih parametara (kao što su naziv, cijena, količine za određene veličine itd.). Administratoru je također omogućeno ažuriranje informacija željenog artikla (ovime se pokriva slučaj da se dostavila određena količina neke veličine nekog proizvoda), administrator kroz sučelje Chic Boutiquea povećava količine odgovarajućeg artikla! 
Dok se spomenuta baza odjevnih artikala nalazi u cloudu (phpMyAdmin), baza korisnika (kupaca i administatora) nalazi u bazi SQL Management Studia. Raspodjela kao takva bila je potrebna radi dinamičkog učitavanja fotografija artikala, no u prilog ide i činjenica kako je decentralizirana baza sigurnija od centralizirane! 

## 2.2 Opis i dizajn softverskog sustava 
Opis:
Korisnici (kupci i administratori) nemaju problema sa svladavanjem UI Chic Boutique aplikacijskog rješenja, također u samu aplikaciju ugrađene su informacije o trenutnoj stranici na kojoj smo pozicionirani. Riječ je o ikoni upitnika u gornjem desnom kutom čijim prelaskom miša se pokazuju navedene informacije. Administrator bi dakako trebao biti više upoznat sa samim UI te po potrebi pružati pomoć korisnicima te imati razumijevanje ove dokumentacije. 
Sam API aplikacije je jedinstven i sva prava na isti polaže Chic Boutique, odnosno Kritiq Team, osim dijaloškog okvira kartičnog plaćanja čiji API pripada spomenutom Braintree Gatewayu. 

Dizajn:
Dizajn interakcije aktera u cjelokupnom procesu prikazana je dijagramom:

![entity drawio](https://user-images.githubusercontent.com/80068983/186504677-ab3244df-4843-44b9-b137-e63d72d646e6.png)

## 2.3 Baza podataka
Baza kao što je već spomenuto decentralizirana je, a jasnije se može vidjeti u prikazu ERA dijagrama u sljedećem poglavlju. Riječ je o lokalnoj bazi podataka s dvjema tablicama nazvanim "Registracija_korisnika" i "Administrator" ovdje nazvanim "Korisnik" i "Vrsta korisnika", više je opisano u nastavku:

* Korisnik - sadrži sve potrebne podatke o korisniku, koji god da on bio, kao što su e-mail, ime, lozinka (i ponovljena lozinka)

* Vrsta korisnika - pomoćna je tablica stvorena u ERA modelu koja direktno korelira s tablicom "Korisnik" te služi za distinkciju između tri vrste korisnika (neregistrirani, registrirani kupac te administrator)

* Artikli ☁️ - tablica je decentralizirana od lokalnih tablica korisnika (u MS SQL Management Studiju) te svoje mjesto nalazi na phpMyAdminu u cloudu, a sadrži sve potrebne informacije o odjevnim artiklima odnosno same artikle. Riječ je o nazivu, jediničnoj cijeni, količini posebnoj za svaku veličinu (koje su S (small), M (medium), L (large), sliku, tip artikla (kao kratki rukav, sandale, suknje itd.) te oznaku artikla (kao hlace, majice...)

## 2.4 ERA model

![PI era dijagram drawio](https://user-images.githubusercontent.com/80068983/186523939-953dd0f7-7519-45ae-89a0-72f8ca13f3d9.png)

## 2.5 Korištenje aplikacije Chic Boutique 

### 2.5.1 Neregistrirani korisnik
Neregistrirani korisnik je onaj koji pri prijavi izabere opciju "Nastavi kao Gost". Ovim putem otvara mu se početni ekran dobrodošlice no njegovo ime jest "Guest". Omogućen mu je pregled artikala, ali ne i kupovanje istih. Slično je u internetskim aplikacijama gdje je gostu omogućen cijeli proces sve do samog plaćanja, ovime se kupca zaintrigira dovoljno da se vrati na stranice registracije gdje će se poželjeti registrirati kako bi se mogao prijaviti vlastitim računom i upotpuniti kupnju. 

### 2.5.2 Registrirani korisnik (kupac)
Korisniku je omogućen izbor na stranicama "Prijava_ili_registracija" gdje odlaskom na "Prijava" unosi ispravne podatke čija se valjanost i pripadnost pregledava u lokalnoj bazi podataka. Ispravne vjerodajnice dopuštaju ulazak korisniku kao kupcu u ostatak aplikacije gdje mu je omogućen pregled svih odjevnih artikala (majice, hlače, haljine, obuća), pretraga istih prema ključnim riječima, uzlazno / silazno sortiranje prema cijeni, filtriranje proizvoda prema nekim parametrima (za majice će to biti dužina rukava dok će za haljine to biti haljine ili suknje). Jednom odabran proizvod otvara se u detaljnom pogledu gdje se mogu pročitati detalji o proizvodi jednako kao i komentari korisnika. Omogućeno je dodavanje proizvoda u košaricu prije čega je potrebno odabrati željenu veličinu proizvoda (u tom trenutku pojavljuje se dostupna količina) te željenu količinu (koja mora biti unutar dopustive granice). Jednom dodan artikl nalazi se u košarici koju je moguće u potpunosti isprazniti ili izbrisati određeni artikl, za cijelo to vrijeme kupcu je omogućen prikaz ukupne cijene košarice koju plaća jednom kada odluči kliknuti na "Izbor plaćanja" gdje mu je dana opcija plaćanja karticom. Plaćanje karticom otvara Braintree Gateway API u kojemu uz unos broja kartice i datuma isteka (pod uvjetom da su ispravni) dobivamo stranicu zahvale te je kupac time direktno ažurirao zalihe količina na cloud bazi artikala. Ispisuje se .pdf datoteka računa. 

![PI kupac Use Case Diagram](https://user-images.githubusercontent.com/80068983/186707956-3f813922-b2dd-4d24-b72e-616b1eb8acee.PNG)

### 2.5.3 Korisnik (administrator)
Za razliku od kupca, administrator nema potrebe za registracijom, a razlog tomu je se na njega gleda kao da zna svoje vjerodajnice koje su predefinirane u lokalnoj bazi, tablici administratora. Pokušavajući se prijaviti administrator unosi posebne vjerodajnice koje se provjeravaju u posebnom dijelu baze, nakon toga dobiva sličan prikaz aplikacije. Za razliku od kupca on nema mogućnosti ni potrebe ostavljati komentare na proizvode već u svakom trenutku vidi sve dostupne količine za sve aktivne proizvode te ima mogućnost kompletne manipulacije nad njima. Za razliku od kupca koji može samo umanjiti količine proizvoda svojom kupnjom, administrator kroz UI ove aplikacije može povećati količine, smanjiti, obrisati kompletno neki od artikala, stvoriti novi i naravno mijenjati jediničnu cijenu i ostale atribute baš kao i same količine. 

![PI administrator Use Case Diagram](https://user-images.githubusercontent.com/80068983/186705629-d2b0bf84-602d-4b6e-af1d-b02b7feb68a7.PNG)

# 2.6 Detaljna specifikacija: Pregled odjevnih artikala
Pregledu odjevnih artikala mogu pristupiti i neregistrirani korisnici (Guest) i korisnici registrirani u bazi te prijavljeni. Pregled artikala sastoji se od dinamičnog čitanja baze podataka sa svim odjevnim artiklima u jednoj tablici "Artikli" sa svim njihovim informacijama! Baza se kao što je i navedeno nalazi na phpMyAdminu odnosno u "cloudu" za razliku od baze svih korisnika koji su stacionirani na lokalnoj bazi podataka u MS SQL Management Studiju. Za razliku od pregleda od strane kupaca, administratori imaju nešto drugačiji pregled!

## Model aktivnosti: Pregled odjevnih artikala
![PI pregled artikala activity diagram](https://user-images.githubusercontent.com/80068983/186909697-05e3cd87-af65-441d-b8b4-395c2f11c676.png)

## Model podataka: Pregled odjevnih artikala
![PI era pregled artikala Entity Relationship Diagram](https://user-images.githubusercontent.com/80068983/187030118-70334ba9-874b-481c-abfb-a1c0e7b8abeb.png)

## Dijagram klasa: Pregled odjevnih artikala
![PI pregled artikala Class Diagram Example](https://user-images.githubusercontent.com/80068983/187037256-4bdb7844-40a9-40bf-afbf-010192483b42.png)

## Podatkovni skup: Pregled odjevnih artikala
Tablica: Artikli
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Korisnik ID | INT | Da
Naziv artikla | TEXT | Da
Cijena artikla | FLOAT | Da
Veličina S | INT | Da
Veličina M | INT | Da
Veličina L | INT | Da
Slika artikla | LONGBLOB | Da
Tip artikla | TEXT | Da
Oznaka artikla | TEXT | Da

## Pravila: Pregled odjevnih artikala
Kupcu se moraju prikazati svi odjevni artikli koji se trenutno nalaze u bazi obzirom na njegov odabir iz padajućeg izbornika (Majice, Hlače, Haljine, Obuća) te po potrebi filtrirani, sortirani, pretraženi samo određeni artikli.

## Preduvjeti: Pregled odjevnih artikala
Korisnik mora biti prijavljen (što znači da prethodno mora biti registriran) ili aplikaciji pristupiti kao gost (Guest user). Nakon ulaska na početni zaslon, pozicionira se na izbornu traku u gornjem dijelu aplikacije (tzv. banner).

## Finalna stanja: Pregled odjevnih artikala
Klikom na ikonu odjeće (sličica haljine) u banneru, klikom na određeni tip artikla (Majice, Hlače, Haljine, Obuća) prikazuju se svi dostupni artikli u dinamičkom prikazu u stilu slika + naziv + cijena proizvoda.

## Prozori: Pregled odjevnih artikala
![Izrezak2](https://user-images.githubusercontent.com/80068983/187255717-e8ba9b79-e32c-475b-96e5-7fb06b700a2d.PNG)
![Izrezak3](https://user-images.githubusercontent.com/80068983/187255742-03805511-2bb2-4346-9883-1830d46fb6d6.PNG)
![Izrezak4](https://user-images.githubusercontent.com/80068983/187255771-74354798-d642-4335-9ef5-f3375420860e.PNG)


# 2.7 Detaljna specifikacija: Detaljni pregled odjevnog artikla
Detaljnom pregledu odjevnog artikla mogu pristupiti i neregistrirani korisnici (Guest) i korisnici registrirani u bazi te prijavljeni. Pregledu pojedinog artikla pristupa se s pregleda svih artikala (određene vrste (primjer Majice)), klikom na željeni artikl. Otvara se nova forma koja nudi pregled samo odabranog artikla te sadrži sve informacije: ID artikla, naziv, cijenu, sliku te sada i veličine (S, M, L) koje nisu bile prezentirane na prethodnoj formi. Kupcima je omogućeno dodavanje artikla u košaricu, ali ne prije no što su odabrali željenu veličinu i dopuštenu količinu (ona koja se nalazi na skladištu) za isti proizvod. Odabirom željen veličine, pojavljuje se količina trenutno dostupna (čitana sa skladišta) te je kupac u mogućnosti za 30kom majice 6 veličine M izabrati upravo to, maksimalno 30kom. 
Na istome prozoru omogućeno mu je čitati i ostavljati komentare za odabrani artikl.

## Model aktivnosti: Detaljni pregled odjevnog artikla
![PI detaljni pregled artikla activity diagram](https://user-images.githubusercontent.com/80068983/186909722-bd094d99-8692-4145-bb7b-d20a820c50a8.png)

## Model podataka: Detaljni pregled odjevnog artikla
![PI era pregled artikala Entity Relationship Diagram](https://user-images.githubusercontent.com/80068983/187030124-7fbf414e-9cce-4611-a207-33993dcea13e.png)

## Dijagram klasa: Detaljni pregled odjevnog artikla
![PI detaljni pregled artikla Class Diagram](https://user-images.githubusercontent.com/80068983/187228432-5b4038b3-ad98-4f89-bc7b-c54b2bd1d7ba.png)

## Podatkovni skup: Detaljni pregled odjevnog artikla
Tablica: Artikli
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Korisnik ID | INT | Da
Naziv artikla | TEXT | Da
Cijena artikla | FLOAT | Da
Veličina S | INT | Da
Veličina M | INT | Da
Veličina L | INT | Da
Slika artikla | LONGBLOB | Da
Tip artikla | TEXT | Da
Oznaka artikla | TEXT | Da

## Pravila: Detaljni pregled odjevnog artikla
Kupcu se mora prikazati određeni odabrani odjevni artikli koji se trenutno nalaze u bazi obzirom na njegov odabir iz prethodnog prikaza svih artikala. Detaljnom prikazu informacija (ID, naziv, jedinična količina, dostupne količine za veličine (S, M, L) te slika) može se pristupiti samo kao što je navedeno.

## Preduvjeti: Detaljni pregled odjevnog artikla
Korisnik mora biti prijavljen (što znači da prethodno mora biti registriran) ili aplikaciji pristupiti kao gost (Guest user). Nakon ulaska na početni zaslon, pozicionira se na izbornu traku u gornjem dijelu aplikacije (tzv. banner). Nakon toga mora kliknuti na jedan željeni odjevni artikl.

## Finalna stanja: Detaljni pregled odjevnog artikla
Klikom na jedan željeni odjevni artikl u prikazu svih artikala, prikazuju se sve detaljne informacije o artiklu. Dostavljanje u košaricu moguće dopustivo je ukoliko korisnik odabere veličinu i (dopustivu) količinu za željeni artikl.

## Prozori: Detaljni pregled odjevnog artikla
![Izrezak5](https://user-images.githubusercontent.com/80068983/187255829-b07c9be7-ec6a-4a0b-86b7-d93f50cbed21.PNG)
![Izrezak6](https://user-images.githubusercontent.com/80068983/187255850-f014b26d-2132-4db2-98b8-de2450c6bead.PNG)


# 2.8 Detaljna specifikacija: Pregled košarice
Jednom uspješno dodani artikli nalaze se u aktivnoj košarici. Košaricu je moguće pregledati klikom na akcijskim gumbić košarice, a ona otvara tablični prikaz svih artikala sa svojim detaljima (id, naziv, odabrana veličina, jedinična cijena, odabrana količina, ukupna cijena (jedinična cijena * količina)), a van tablice se prikazuje ukupni trošak svih artikala (suma stupca ukupne cijene). Nastaviti dalje, odnosno kliknuti na "Izbor plaćanja" jedino je moguće kao prijavljeni korisnik te naravno ako se nešto nalazi u košarici. Isto tako moguće je obrisati željeni artikl ili isprazniti cijelu košaricu, preduvjet je naravno da se u košarici nalazi bar jedan artikl (odnosno u tablici bar jedan red). 

## Model aktivnosti: Pregled košarice
![PI pregled košarice activity diagram](https://user-images.githubusercontent.com/80068983/186909760-03b1c6d6-1532-44a4-8dd1-ba4b725e5125.png)

## Model podataka: Pregled košarice
![PI era pregled artikala Entity Relationship Diagram](https://user-images.githubusercontent.com/80068983/187030382-ffdde64a-0c6e-4f01-bc8f-d918d1f3722b.png)

## Dijagram klasa: Pregled košarice
![PI kosarica Class Diagram](https://user-images.githubusercontent.com/80068983/187231432-94e26cc9-5cfb-4aa2-ab51-59964fa76d12.png)

## Podatkovni skup: Pregled košarice
Tablica: Korisnik
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Vrsta korisnika ID | INT | Da
Vrsta korisnika vrsta | TEXT | Da
Korisnik ID | INT | Da
Korisničko ime | TEXT | Da
Korisnička lozinka | FLOAT | Da
Korisnička ponovljena lozinka | INT | Da
Korisnički e-mail | INT | Da

Tablica: Artikli
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Korisnik ID | INT | Da
Naziv artikla | TEXT | Da
Cijena artikla | FLOAT | Da
Veličina S | INT | Da
Veličina M | INT | Da
Veličina L | INT | Da
Slika artikla | LONGBLOB | Da
Tip artikla | TEXT | Da
Oznaka artikla | TEXT | Da

## Pravila: Pregled košarice
Korisniku se moraju prikazati svi artikli u formi košarice (sličica košarice za kupnju) u obliku tablice (dataGridView) koje je prethodno uspješno dodao u istu. Nastavak na kupnju moguć je ukoliko košarica nije prazna i ukoliko je korisnik prijavljen, tj. ne pristupa trgovini kao gost.

## Preduvjeti: Pregled košarice
Korisnik mora pristupiti pregledu svih artikala preko padajućeg izbornika te klikom na željeni na formi detaljnog pregleda izabrati veličinu te dopustivu količinu za istu. 

## Finalna stanja: Pregled košarice
Klikom na košaricu (sličicu košarice za kupnju) otvara se forma s tablicom svih prethodno dodanih odjevnih artikala. Klikom na "obriši stavku" odabrani artikl se miče iz košarice te klikom na "isprazni košaricu" svi artikli trenutno prisutni se miču iz nje. Prisustvo barem jednog artikla uvjet je za nastavak na plaćanje. 

## Prozori: Pregled košarice
![Izrezak7](https://user-images.githubusercontent.com/80068983/187255902-554b6809-521f-4a52-b001-0f9f76f397b6.PNG)


# 2.9 Detaljna specifikacija: Kupnja odjevnih artikala
Jedini dijaloški okvir u cijeloj aplikaciji. Moguće mu je pristupiti samo kao prijavljeni korisnik (Kupac) te s artiklima u košarici. Jednom kada korisnik klikne "Izbor plaćanja" na pregledu košarice dobiva se forma izbora načina plaćanja gdje se bira kartično plaćanje ("Plaćanje karticom"). Dijaloški okvir tada učitava Dropdown UI, odnosno kod koji se pokreće simulira web stranicu (proces plaćanja karticom na webu) kroz BrainTree Gateway API. Ovdje su nam prikazane dostupne prepoznatljive kartice te dva mjesta unosa podataka, jedan od njih je naravno za broj kartice, dok je drugi za datum isteka kartice. Upisom broja (jednog od ponuđenih na stranicama BrainTreea) server prepoznaje o kojem tipu kartice jest riječ te mijenja ikonu prema potrebi. Upisani podaci se provjeravaju te po uspješnom završetku dijaloški okvir se zatvara te se otvara onaj WinFormsa (mali okvir sa zahvalom na kupnji). U istome trenutku SQL Querry je procesiran na strani clouda (tablica s artiklima) te su umanjene količine za odabrane veličine i njihove proizvode. Također, dobivamo .pdf datoteku u kojoj je zapisana transakcija odnosno ovo je svojevrsni račun.

## Model aktivnosti: Kupnja odjevnih artikala
![PI kupnja odjevnih artikala activity diagram](https://user-images.githubusercontent.com/80068983/186909828-28e6fd95-79fc-4e81-9c24-ec0e05d41a0c.png)

## Model podataka: Kupnja odjevnih artikala
![PI era pregled artikala Entity Relationship Diagram](https://user-images.githubusercontent.com/80068983/187030150-fb36980a-cf2b-4295-a663-24374a7e4fd7.png)

## Dijagram klasa: Kupnja odjevnih artikala
![PI kupnja Class Diagram](https://user-images.githubusercontent.com/80068983/187250583-68fefed8-2ad8-4b61-86e3-5e4e7cbf2f99.png)

## Podatkovni skup: Kupnja odjevnih artikala
Tablica: Korisnik
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Vrsta korisnika ID | INT | Da
Vrsta korisnika vrsta | TEXT | Da
Korisnik ID | INT | Da
Korisničko ime | TEXT | Da
Korisnička lozinka | FLOAT | Da
Korisnička ponovljena lozinka | INT | Da
Korisnički e-mail | INT | Da

Tablica: Artikli
Atribut | Tip | Obavezni podatak
------ | ----- | ------------------ 
Artikli ID | INT | Da
Korisnik ID | INT | Da
Naziv artikla | TEXT | Da
Cijena artikla | FLOAT | Da
Veličina S | INT | Da
Veličina M | INT | Da
Veličina L | INT | Da
Slika artikla | LONGBLOB | Da
Tip artikla | TEXT | Da
Oznaka artikla | TEXT | Da

## Pravila: Kupnja odjevnih artikala
Korisniku se mora prikazati dijaloški okvir za unos kartičnih podataka koji onemogućuje klik na vanjske okvire sve dok njegovi uvjeti nisu ispunjeni ili se ne odabere u potpunosti zatvoriti. 

## Preduvjeti: Kupnja odjevnih artikala
Dijaloški okvir za kartično plaćanje pojavljuje se samo u jednom jedinom slučaju, a to je kada je registrirani i trenutno prijavljeni korisnik napunio svoju košaricu željenim artiklima te na izboru plaćanja izabrao upravo ovaj način.

## Finalna stanja: Kupnja odjevnih artikala
Klikom na "Placanje karticom" dijaloški okvir Dropdown UI sa stranica BrainTree Gatewaya se otvara te emulira internetski prikaz za kartično plaćanje narudžbi. Otvara se UI s dva tekstualna polja za unos podataka: broj kartice i datum isteka. Unosom valjanih vjerodajnica zahtjev za narudžbom je procesiran u obliku ažuriranja baze podataka (skladišta) na način smanjenja zaliha kupljenih artikala te se ujedno i formira .pdf račun.

## Prozori: Kupnja odjevnih artikala
![Izrezak13](https://user-images.githubusercontent.com/80068983/187256025-eb86438e-707b-4343-8844-ca75732bf71a.PNG)
![Izrezak9](https://user-images.githubusercontent.com/80068983/187256045-0e37132b-46be-4fca-9035-ef05270769a9.PNG)
![Izrezak10](https://user-images.githubusercontent.com/80068983/187256074-d59d8086-1c3b-44df-9031-97c5f900a181.PNG)
![Izrezak11](https://user-images.githubusercontent.com/80068983/187256112-1f09fcca-88bb-44f3-b8f3-d20ee38fb618.PNG)
![Izrezak8](https://user-images.githubusercontent.com/80068983/187259829-332084fa-87c6-4515-b0a9-16a000943644.PNG)
![Izrezak12](https://user-images.githubusercontent.com/80068983/187258719-44ac2954-2930-44b7-8d6e-95e5411192c2.PNG)

## 2.9.1 BrainTree Gateway API - plaćanje kreditnom karticom
[BrainTree Gateway](https://www.braintreepayments.com/hr)

[.NET SDK](https://github.com/braintree/braintree_dotnet) korišten za izradu servera koji služi plaćanju karticom

[Apache Netbeans](https://netbeans.apache.org/) služio je za stvaranje stranice Braintree na koji se način onda izradio DropDown UI, a stranica poslužila za simuliranje stvarne stranice. 

[Xampp](https://www.apachefriends.org/) služio je za simulaciju (Xamp Control Panel). Isti softver korišten za localhost phpMyAdmina (bazu artikala).

Programski [kod](https://developer.paypal.com/braintree/docs/start/drop-in) kopiran:

```
<!DOCTYPE html>
<!--
To change this license header, choose License Headers in Project Properties.
To change this template file, choose Tools | Templates
and open the template in the editor.
-->
<?php
if (isset($_GET['token'])) {
   $token = $_GET['token'];
}
?>
<html>
    <head>
  <meta charset="utf-8">
        <script src="https://js.braintreegateway.com/web/dropin/1.31.2/js/dropin.min.js"></script>
    </head>
<body>
<form id="payment-form" action="http://localhost:8000/" method="post">
  <div id="dropin-container"></div>
      <input type="submit" />
    <input type="hidden" id="nonce" name="payment_method_nonce"/>
  </form>
  <script type="text/javascript">
        const form = document.getElementById('payment-form');
braintree.dropin.create({
  authorization: <?php echo"'".$token."'";?>,
  container: '#dropin-container'
}, (error, dropinInstance) => {
  if (error) console.error(error);
  form.addEventListener('submit', event => {
    event.preventDefault();
    dropinInstance.requestPaymentMethod((error, payload) => {
      if (error) console.error(error);
      // Step four: when the user is ready to complete their
      //   transaction, use the dropinInstance to get a payment
      //   method nonce for the user's selected payment method, then add
      //   it a the hidden field before submitting the complete form to
      //   a server-side integration
      document.getElementById('nonce').value = payload.nonce;
      var nonce = document.getElementById('nonce').value;
      form.submit();
    });
  });
});
 </script>
<body>
</html>
```
Sekvencijalni dijagram radnji pri interakciji sa serverom:

![PI karticno placanje Sequence Diagram](https://user-images.githubusercontent.com/80068983/186919416-a6e37f76-0f31-48de-9734-d8b98cf8b768.png)

## 2.10. Video prezentacija - Vid Tomljenović
Video prezentacija funkcionalnosti 01, 02, 03 i još mnogo toga:

[Chic Boutique](https://user-images.githubusercontent.com/80068983/188869769-e873436d-d1df-4f5f-9208-16255bca4476.mp4)

# 3. Produkcijska i razvojna okolina
## 3.1 Upute

Nakon što je korisnik preuzeo program, potrebno je preko NuGet package managera preuzeti sljedeće pakete:

[Braintree](https://www.nuget.org/packages/Braintree/)

[CefSharp](https://www.nuget.org/packages/CefSharp.WinForms/)

[PDFsharp](https://www.nuget.org/packages/PDFsharp/)

Tada je aplikaciju moguće pokrenuti u DeBug modu, u slučaju želje za pokretanjem .exe datoteke ista se kao Release mode pokreće: C:\Users\tomlj (publish, setup, PI - INVENTura - kglavan vtomljeno
## 3.2 Testiranje

Testni podaci za prijavu različitih korisnika:
Vrsta korisnika | Korisničko ime | Korisnička lozinka        
------ | ----- | ------------------ 
Administrator   | Kristina       |   KristinaCB1            
Administrator | Vid  | VidCB2
Kupac | probni       | probni2
Gost | (null) | (null)