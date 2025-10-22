## Funkcionalni zahtjevi

| ID zahtjeva | Opis | Prioritet | Izvor | Kriteriji prihvaćanja |
| -------- | ------- | ------- | ------- | ------- |
| **F-01.1**  | Korisnik se mora moći prijaviti e-mail adresom. | Visok | Zahtjev dionika | Korisniku mora biti omogućena prijava e-mail adresom i lozinkom. Pri registraciji se inicijalna lozinka mora promijeniti prvom prijavom. |
| **F-01.2**  | Korisnik se mora moći prijaviti OAuth 2.0 vjerodajnicama. | Visok | Zahtjev dionika | Korisnik mora imati mogućnost prijave i registracije preko OAuth 2.0 servisa (Google/Apple/Microsoft). Treba imati mogućnost povezivanja više OAuth 2.0 identiteta.|
| **F-01.3**  | Korisnik mora imati mogućnost 2FA-a. | Visok | Zahtjev dionika | 2FA mora biti omogućen, ali i opcionalan. |
| **F-02.1**  | Korisnik mora moći na profilu izabrati razinu vještine. | Visok | Zahtjev dionika | Korisnik mora moći izabrati jednu od sljedećih razina vještina: početnik, srednji ili napredni. |
| **F-02.2**  | Korisnik mora moći na profilu izabrati preferencije vezane za sastojke. | Visok | Zahtjev dionika | Mora postojati mogućnost odabira alergena, prehrambenih preferencija i omiljenih kuhinja. |
| **F-03.1**  | Instruktorima na profilu mora biti vidljive osnovne informacije. | Srednji | Zahtjev dionika | Na profilu instruktora mora biti vidljiva biografija, specijalizacija, popis recepata i lekcija, raspored radionica, prosječna ocjena i recenzije. |
| **F-03.2**  | Instruktor mora moći objaviti video lekcije. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava video uradaka. |
| **F-03.3**  | Instruktor mora moći objaviti recepte. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava tekstualnih recepata koji sadrže precizne mjere (metričke i imperijalne), vrijeme pripreme i kuhanja, razinu težine, nutritivne vrijednosti, sastojke i oznaku alergena. |
| **F-03.4**  | Instruktor mora moći objaviti kvizove. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava kvizova koje korisnici rješavaju pri završetku instrukcije. |
| **F-03.5**  | Instruktor mora moći objaviti live radionice. | Visok | Zahtjev dionika | Instruktorima mora biti omogućena objava live radionica preko vanjskog servera. |
| **F-03.6**  | Instruktor mora moći upravljati rasporedom live radionica. | Visok | Zahtjev dionika | Instruktor mora moći objaviti raspored live radionica te ga mijenjati po potrebi. |
| **F-04.1**  | Administrator mora moći odobriti instruktora. | Visok | Zahtjev dionika | Administratoru mora biti omogućena verifikacija instruktora provjerom uploadanih identifikacijskih dokumenata. |
| **F-04.2**  | Administrator mora moći suspendirati korisnika. | Visok | Zahtjev dionika | Administratoru mora biti omogućena moderacija putem suspendiranja korisnika. |
| **F-04.3**  | Administrator mora imati pristup podatcima za analitiku. | Nizak | Zahtjev dionika | Administrator mora moći voditi analitiku: broj aktivnih korisnika, stopa zadržavanja, dovršavanje tečajeva i popularnost tema. |
| **F-05**  | Platforma mora sadržavati tečajeve, module i lekcije. | Visok | Zahtjev dionika | Instrukcije su podijeljene po principu tečaj->modul->lekcija. |
| **F-06**  | Korisnik mora moći dobiti kupovnu listu. | Nizak | Zahtjev dionika | Iz popisa sastojaka iz recepata se mora generirati kupovna lista. |
| **F-07.1**  | Korisnik mora moći ocijeniti i komentirati sadržaj. | Srednji | Zahtjev dionika | Korisniku mora biti omogućeno komentiranje i ocjenjivanje, što mora biti vidljivo na profilu instruktora. |
| **F-07.2**  | Komentari moraju biti moderirani. | Srednji | Zahtjev dionika | Administrator mora moći brisati neprimjerene komentare. |
| **F-08**  | Korisnik mora moći riješiti kviz. | Visok | Zahtjev dionika | Korisnik mora imati mogućnost rješavanja kviza na kraju instrukcije. |
| **F-09.1**  | Live radionice moraju biti sinkronizirane s vanjskim kalendarom. | Nizak | Zahtjev dionika | Mora postojati sinkronizacija s vanjskim kalendarom poput Google Calendara ili CalDAV-a. |
| **F-09.2**  | Moraju se slati podsjetnici za live radionice. | Nizak | Zahtjev dionika | Korisnici moraju dobiti podsjetnike za live radionice 24 h, 1 h i 10 min prije njihovog početka. |
| **F-09.3**  | Live radionice moraju biti omogućene putem integriranog servisa. | Visok | Zahtjev dionika | Mora biti omogućen streaming preko integriranog servisa (Zoom, Jitsi, Whereby). |
| **F-09.4**  | Live radionice moraju pružati dokumente za pripremu. | Srednji | Zahtjev dionika | Mora biti omogućeno objavljivanje dokumenta za pripremu koji sadrži sastojke i pribor. |
| **F-09.5**  | Live radionice se moraju moći pohraniti nakon završetka. | Visok | Zahtjev dionika | Mora biti omogućeno pohranjivanje radionice kao snimke po zahtjevu. |
| **F-10**  | Aktivnost korisnika se mora pratiti. | Visok | Zahtjev dionika | Aktivnost korisnika se mora moći pratiti, prikazivati se na profilu te se koristiti za izradu personaliziranog sadržaja. |
| **F-11.1**  | Mora biti omogućeno pretraživanje po preferencijama. | Visok | Zahtjev dionika | Korisnik mora moći pretraživati sadržaj prema prehrambenim preferencijama. |
| **F-11.2**  | Korisnik mora dobiti personalizirane preporuke. | Visok | Zahtjev dionika | Korisnik dobiva personalizirane preporuke na temelju ciljeva, prehrambenih preferencija i povijest korištenja. Uz preporuke mora dobiti poruku koja objašnjava zašto je sadržaj preporučen. |
| **F-12**  | Korisnik i instruktor moraju moći objaviti fotografije. | Visok | Zahtjev dionika | Korisniku i instruktoru mora biti omogućen upload slike u svrhu ocjenjivanja recepta ili verifikacije identiteta. |
| **F-13.1**  | Korisnik mora moći dobiti digitalni certifikat. | Visok | Zahtjev dionika | Pri završetku tečaja korisnik treba dobiti certifikat u obliku PDF-a. |
| **F-13.2**  | Korisnik mora moći dobiti oznaku na profilu. | Srednji | Zahtjev dionika | Pri završetku tečaja korisnik treba dobiti oznaku na profilu. |
| **F-14**  | Obavijesti se moraju slati putem e-mail servisa i push obavijesti. | Visok | Zahtjev dionika | Obavijesti (poput onih za live radionice) se moraju slati putem e-mail servisa i push obavijesti. |