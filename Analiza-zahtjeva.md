## Funkcionalni zahtjevi

| ID zahtjeva | Opis | Prioritet | Izvor | Kriteriji prihvaćanja |
| -------- | ------- | ------- | ------- | ------- |
| **F-01.1**  | Korisnik se mora moći prijaviti e-mail adresom. | Visok | Zahtjev dionika | Korisniku mora biti omogućena prijava e-mail adresom i lozinkom. Pri registraciji se inicijalna lozinka mora promijeniti prvom prijavom. |
| **F-01.2**  | Korisnik se mora moći prijaviti OAuth 2.0 vjerodajnicama. | Visok | Zahtjev dionika | Korisnik mora imati mogućnost prijave i registracije preko OAuth 2.0 servisa (Google/Apple/Microsoft). Treba imati mogućnost povezivanja više OAuth 2.0 identiteta.|
| **F-01.3**  | Korisnik mora imati mogućnost 2FA-a. | Visok | Zahtjev dionika | 2FA mora biti omogućen, ali i opcionalan. |
| **F-02.1**  | Polaznik mora moći na profilu izabrati razinu vještine. | Visok | Zahtjev dionika | Polaznik mora moći izabrati jednu od sljedećih razina vještina: početnik, srednji ili napredni. |
| **F-02.2**  | Polaznik mora moći na profilu izabrati preferencije vezane za sastojke. | Visok | Zahtjev dionika | Mora postojati mogućnost odabira alergena, prehrambenih preferencija i omiljenih kuhinja. |
| **F-03.1**  | Instruktorima na profilu mora biti vidljive osnovne informacije. | Srednji | Zahtjev dionika | Na profilu instruktora mora biti vidljiva biografija, specijalizacija, popis recepata i lekcija, raspored radionica, prosječna ocjena i recenzije. |
| **F-03.2**  | Instruktor mora moći objaviti video lekcije. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava video uradaka. |
| **F-03.3**  | Instruktor mora moći objaviti recepte. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava tekstualnih recepata koji sadrže precizne mjere (metričke i imperijalne), vrijeme pripreme i kuhanja, razinu težine, nutritivne vrijednosti, sastojke i oznaku alergena. |
| **F-03.4**  | Instruktor mora moći objaviti kvizove. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava kvizova koje polaznici rješavaju pri završetku instrukcije. |
| **F-03.5**  | Instruktor mora moći objaviti live radionice. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava live radionica preko vanjskog servera. |
| **F-03.6**  | Instruktor mora moći upravljati rasporedom live radionica. | Visok | Zahtjev dionika | Instruktor mora moći objaviti raspored live radionica te ga mijenjati po potrebi. |
| **F-04.1**  | Administrator mora moći odobriti instruktora. | Visok | Zahtjev dionika | Administratoru mora biti omogućena verifikacija instruktora provjerom uploadanih identifikacijskih dokumenata. |
| **F-04.2**  | Administrator mora moći suspendirati korisnika. | Visok | Zahtjev dionika | Administratoru mora biti omogućena moderacija putem suspendiranja korisnika. |
| **F-04.3**  | Administrator mora imati pristup podatcima za analitiku. | Nizak | Zahtjev dionika | Administrator mora moći voditi analitiku: broj aktivnih korisnika, stopa zadržavanja, dovršavanje tečajeva i popularnost tema. |
| **F-05**  | Platforma mora sadržavati tečajeve, module i lekcije. | Visok | Zahtjev dionika | Instrukcije su podijeljene po principu tečaj->modul->lekcija. |
| **F-06**  | Polaznik mora moći dobiti kupovnu listu. | Nizak | Zahtjev dionika | Iz popisa sastojaka iz recepata se mora generirati kupovna lista. |
| **F-07.1**  | Korisnik mora moći ocijeniti i komentirati sadržaj. | Srednji | Zahtjev dionika | Korisniku mora biti omogućeno komentiranje i ocjenjivanje, što mora biti vidljivo na profilu instruktora. |
| **F-07.2**  | Komentari moraju biti moderirani. | Srednji | Zahtjev dionika | Administrator mora moći brisati neprimjerene komentare. |
| **F-08**  | Polaznik mora moći riješiti kviz. | Visok | Zahtjev dionika | Polaznik mora imati mogućnost rješavanja kviza na kraju instrukcije. |
| **F-09.1**  | Live radionice moraju biti sinkronizirane s vanjskim kalendarom. | Nizak | Zahtjev dionika | Mora postojati sinkronizacija s vanjskim kalendarom poput Google Calendara ili CalDAV-a. |
| **F-09.2**  | Moraju se slati podsjetnici za live radionice. | Nizak | Zahtjev dionika | Korisnici moraju dobiti podsjetnike za live radionice 24 h, 1 h i 10 min prije njihovog početka. |
| **F-09.3**  | Live radionice moraju biti omogućene putem integriranog servisa. | Visok | Zahtjev dionika | Mora biti omogućen streaming preko integriranog servisa (Zoom, Jitsi, Whereby). |
| **F-09.4**  | Live radionice moraju pružati dokumente za pripremu. | Srednji | Zahtjev dionika | Mora biti omogućeno objavljivanje i pregled dokumenta za pripremu koji sadrži sastojke i pribor. |
| **F-09.5**  | Live radionice se moraju moći pohraniti nakon završetka. | Visok | Zahtjev dionika | Mora biti omogućeno pohranjivanje radionice kao snimke po zahtjevu. |
| **F-10**  | Aktivnost korisnika se mora pratiti. | Visok | Zahtjev dionika | Aktivnost korisnika se mora moći pratiti, prikazivati se na profilu te se koristiti za izradu personaliziranog sadržaja. |
| **F-11.1**  | Mora biti omogućeno pretraživanje po preferencijama. | Visok | Zahtjev dionika | Korisnik mora moći pretraživati sadržaj prema prehrambenim preferencijama. |
| **F-11.2**  | Korisnik mora dobiti personalizirane preporuke. | Visok | Zahtjev dionika | Korisnik dobiva personalizirane preporuke na temelju ciljeva, prehrambenih preferencija i povijest korištenja. Uz preporuke mora dobiti poruku koja objašnjava zašto je sadržaj preporučen. |
| **F-12**  | Korisnik mora moći objaviti fotografije. | Visok | Zahtjev dionika | Korisniku mora biti omogućen upload slike u svrhu ocjenjivanja recepta ili verifikacije identiteta. |
| **F-13.1**  | Polaznik mora moći dobiti digitalni certifikat. | Visok | Zahtjev dionika | Pri završetku tečaja polaznik treba dobiti certifikat u obliku PDF-a. |
| **F-13.2**  | Polaznik mora moći dobiti oznaku na profilu. | Srednji | Zahtjev dionika | Pri završetku tečaja polaznik treba dobiti oznaku na profilu. |
| **F-14**  | Obavijesti se moraju slati putem e-mail servisa i push obavijesti. | Visok | Zahtjev dionika | Obavijesti (poput onih za live radionice) se moraju slati putem e-mail servisa i push obavijesti. |
| **F-15**  | Korisnici se moraju moći odjaviti iz profila. | Visok | Zahtjev dionika | Mora biti omogućena odjava korisnika. |
| **F-16**  | Korisnici moraju moći izbrisati svoj profil. | Visok | Zahtjev dionika | Mora biti omogućeno brisanje profila. |

## Dionici

| ID dionika | Naziv | Uloga | Funkcije |
| -------- | ------- | ------- | ------- |
| D-1 | Administrator | Inicijator | F-01.1, F-01.2, F-01.3, F-04.1, F-04.2, F-04.3, F-07.2, F-10, F-11.1, F-15, F-16|
| D-2 | Instruktor | Inicijator | F-01.1, F-01.2, F-01.3, F-03.1, F-03.2, F-03.3, F-03.4, F-03.5, F-03.6, F-07.1, F-09.1, F-09.2, F-09.3, F-09.4, F-09.5, F-10, F-11.1, F-11.2, F-12, F-14, F-15, F-16|
| D-3 | Polaznik | Inicijator | F-01.1, F-01.2, F-01.3, F-02.1, F-02.2, F-06, F-07.1, F-08, F-09.1, F-09.2, F-09.3, F-09.4, F-09.5, F-10, F-11.1, F-11.2, F-12, F-13.1, F-13.2, F-14, F-15, F-16 |

## Nefunkcionalni zahtjevi

### Zahtjevi za održavanje

| ID zahtjeva | Opis | Prioritet |
| -------- | ------- | ------- |
| NF-1.1 | Sustav mora biti jednostavan za održavanje i nadogradnju s jasnim uputama za administratore i programere. | Visok |
| NF-1.2 | Platforma treba biti dostupna 24/7 uz iznimku planiranog održavanja. | Visok |
| NF-1.3 | Downtime zbog ažuriranja ili implementacije novih značajki ne smije trajati duže od 2 sata. | Srednji |
| NF-1.4 | Sustav mora imati implementirane sigurnosne kopije. | Srednji |

### Zahtjevi za sigurnost

| ID zahtjeva | Opis | Prioritet |
| -------- | ------- | ------- |
| NF-2.1 | Korisnički podaci trebaju biti pohranjeni na sigurnoj lokaciji koja podatke štiti enkripcijom u prijenosu (TLS) i mirovanju. | Visok |
| NF-2.2 | Lozinke za prijavu u sustav moraju biti duge minimalno 8 znakova, od kojih je barem jedno veliko slovo, jedan broj i jedan specijalni znak. | Visok |
| NF-2.3 | Sustav mora koristiti OAuth 2.0 za autentikaciju s granularnim ulogama i audit logom. | Visok |
| NF-2.4 | Sustav mora biti u skladu s GDPR zahtjevima, uključujući jasne privole za korištenje podataka, pravo na brisanje i izvoz podataka te minimizaciju i pseudonimizaciju podataka gdje je moguće. | Visok |
| NF-2.5 | Sustav mora implementirati rotaciju ključeva za enkripciju. | Visok |
| NF-2.6 | Sustav mora uključivati zaštite poput ograničenja zahtjeva (rate limiting), detekcije anomalija i zaštite od zlouporaba. | Srednji |

### Zahtjevi za performanse

| ID zahtjeva | Opis | Prioritet |
| -------- | ------- | ------- |
| NF-3.1 | Korisniku se mora omogućiti prijava u sustav koja ne traje duže od 3 sekunde. | Visok |
| NF-3.2 | Pretraživanje i filtriranje sadržaja prema zadanim kriterijima treba biti provedeno unutar 5 sekundi. | Visok |
| NF-3.3 | Platforma mora biti sposobna podnijeti povećanje broja korisnika, sadržaja i live radionica bez degradacije performansi. | Visok |
| NF-3.4 | Vrijeme učitavanja video sadržaja ne smije prelaziti 10 sekundi za prosječnu internetsku vezu (min. 20 Mbps). | Srednji |
| NF-3.5 | Live radionice moraju podržavati minimalno 25 istovremenih sudionika bez gubitka kvalitete prijenosa. | Visok |

### Zahtjevi za upotrebljivost

| ID zahtjeva | Opis | Prioritet |
| -------- | ------- | ------- |
| NF-4.1 | Aplikacija mora biti responzivna i prilagođena različitim veličinama ekrana kako bi korisnici na različitim uređajima imali podjednako efikasnu i upotrebljivu aplikaciju. | Visok |
| NF-4.2 | Korisničko sučelje mora biti intuitivno i lako za korištenje, s jasnom navigacijom između tečajeva, modula i lekcija. | Visok |
| NF-4.3 | Sustav mora pružati jasne poruke o greškama i uputstva za njihovo rješavanje. | Srednji |