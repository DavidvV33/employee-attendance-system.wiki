# 2. Specifikacija dizajna programskog proizvoda za Softver Kadrovska služba u IT poduzeću
## 2.1. Opis slučajeva korištenja
Sljedeći dijagram slučajeva korištenja prikazuje način na koji korisnik može koristiti i biti u interakciji sa sustavom kako bi obavio određene zadatke, za koje je sustav naravno predviđen. Svaki pojedini slučaj korištenja (use case) predstavlja skup akcija koje korisnici mogu izvršiti u interakciji sa sustavom kako bi ostvarili svoje ciljeve ili zadatke. Sve zadatke koje sustav može obavljati te funkcionalnosti koje sadrži detaljno su opisani i obrazloženi prethodno.

![Screenshot_23](https://user-images.githubusercontent.com/126589819/232825900-d7e39c7c-850f-473d-a85b-84851c58baeb.png)



Na početku rada svaki korisnik, koji može biti u ulozi menadžera ili zaposlenika, prijavljuje se u sustav. Dozvoljena je prijava samo osoblju tvrtke. Nakon prijave omogućuje im se pristup funkcionalnostima prema njihovim ulogama. Zaposleniku je omogućeno kreiranje novog zahtjeva, što uključuje unos i odabir već ponuđenih podataka. Korisnici u ulozi menadžer imaju mogućnost pregleda svih zahtjeva u sustavu. Na njima su vidljivi i svi potrebni detalji. Također, omogućeno im je da promjene status svakog zahtjeva nakon donošenja odluke, odnosno da ga ažuriraju u nekom određenom vremenskom periodu. Kako nebi došlo do teške preglednosti podataka i nečitljivosti, zaposlenici moraju odabrati jedan od ponuđenih kadrovskih zahtjeva iz padajućeg izbornika. Svakom menadžeru omogućeno je kreiranje statističkih podataka o nekom skupu zahtjeva, kao što su na primjer sveukupni broj kreiranih zahtejva kroz neki period, broj odobrenih ili odbijenih zahtjeva te drugi slični podaci koji su korisni u daljnjem obavljanju aktivnosti. Nakon što je status zahtjeva promijenjen, zaposlenik dobiva obavijest putem maila o promjeni statusa zahtjeva. Na temelju svih obrađenih zahtjeva izrađuju se izvještaji koji pomažu kod organiziranja ljudskih resursa. 

## 2.2. Specifikacija slučaja korištenja - Prijava osoblja tvrtke u sustav
### 2.2.1. Detaljna specifikacija 
Naziv | Opis
-|-
Naziv | Prijava osoblja tvrtke u sustav
Kratki opis | Svaki zaposlenik tvrtke rad u sustavu započinje na način da se prvo prijavi u sustav. Za to koriste vlastite korisničke podatke kako bi isključivo oni imali pristup funkcionalnostima koje sustav nudi. Kako bi se pojedini zaposlenik uopće mogao prijaviti, mora biti registriran unutar sustava. Registracija uključuje unos i davanje na korištenje privatne podatke svakog zaposlenika. Nakon uspješne registracije i provjere identiteta, moguć je siguran pristup sustavu. Prijava se izvršava na način da svaki zaposlenik u obrazac za prijavu unese korisničko ime i lozinku, podatke koje je odabrao prilikom registracije. Ako se korisničko ime i lozinku podudaraju s onima u bazi postojećih korisnika, zaposleniku će biti dozvoljen pristup. Ukoliko ne postoji zaposlenik s navedenim podacima, nije dozvoljen pristup sustavu. Funkcije koje zaposlenik može izvršavati unutar sustava definirane su prema ulozi u koju je dodijeljen njegov korisnički račun. S obzirom na to, postoje različita sučelja koja se otvaraju korisniku kako bi se ograničile njegove mogućnosti prema trenutnim dozvolama. Prilikom procesa prijave važno je primjeniti dodatne mjere sigurnosti. S obzirom da se radi s osjetljivim podacima zaposlenika tvrtke, važno je da isti ne dospiju tamo gdje nebi trebali. Iznimno je važno da pristup sustavu bude moguć isključivo osoblju tvrtke.
Sudionici | Zaposlenik
Okidači | Zaposlenik tvrtke traže pristup sustavu.
Preduvjet | Osoba je zaposlenik tvrtke koja koristi sustav i ima potrebne korisničke podatke za prijavu.
Stanje sustava nakon uspješnog izvršenja | Zaposlenik je uspješno prijavljen u sustav i ima pristup njegovim funkcionalnostima.
Iznimke | Osoba nije zaposlenik tvrtke i nema odgovarajuće korisničke podatke.
Stanje sustava nakon pojave iznimke | Osoba nije prijavljena u sustav.
Standardni proces | (1) Zaposlenik unosi korisničke podatke za prijavu. <br> (2) Zaposlenik traži pristup sustavu. <br> (3) Sustav privremeno pohranjuje unesene podatke. <br> (4) Sustav uspoređuje unesene podatke sa podacima u bazi radi provjere ispravnosti. <br> (5) Sustav šalje potvrdu o uspješnoj prijavi. <br> (6) Zaposleniku je odobren pristup sustavu. <br> (7) Zaposlenik može koristiti funkcije sustava.  
Alternativni procesi | (1-4) Isto kao u standardnom procesu. <br> (5') Sustav javlja poruku greške kako ne postoji korisnik s navedenim podacima. <br> (6') Korisnik nema mogućnost pristupa sustavu.

### 2.2.2. Skica zaslona uključena u prijavu korisnika u sustav

![Screenshot_6](https://user-images.githubusercontent.com/126589819/232103804-9c2581f8-0169-4a51-ae05-637e269d3f70.png)

### 2.2.3. Dijagram slijeda za prijavu korisnika u sustav

![Screenshot_20](https://user-images.githubusercontent.com/126589819/232821154-2167a51e-0eaa-4475-977f-f3ba11362ab3.png)


Prilikom popunjavanja obrasca za prijavu od strane korisnika, upisani podaci pohranjuju se u sustav. Nakon toga sustav ostvaruje vezu s bazom podataka gdje se provjerava postoji li korisnik s upisanim korisničkim podacima. Ukoliko su uneseni podaci ispravni, iz repozitorija dolazi odgovor sustavu kako su podaci ispravni, sustav u obrazac javlja poruku kako su podaci uspješno dohvaćeni te je time prijava u sustav uspješno izvršena. U protivnom, ako u bazi korisničkih podataka ne postoje korisničko ime i lozinka korisnika koji se pokušava prijaviti, repozitorij sustavu šalje poruku kako navedeni podaci ne postoje. Sustav javlja poruku pogreške u obrazac te je samim time prijava neuspješna i korisnik nema pristup sustavu.

### 2.2.4. Dijagram aktivnosti za prijavu u sustav

![Screenshot_17](https://user-images.githubusercontent.com/126589819/232814236-5ef28d1e-b3ce-41d0-8421-41a5baa7e4c2.png)


Nakon što zaposlenik unese potrebne podatke u obrazac, sustav iste podatke dohvaća. Nakon dohvaćanja, podaci prolaze kroz provejru ispravnosti, odnosno postoji li zaposlenik s unesenim korisničkim podacima. Ako ne postoji, sustav vraća status o neuspješnoj prijavi. Ako su podaci ispravni, sustav će uspješno pronaći odgovarajućeg zaposlenika i vratiti status o uspješnoj prijavi. Nakon aktivnosti provjere, prikazuje se status prijave u sustav. Ukoliko je prijava uspješna zaposlenik pristupa sustavu i njegovim mogućnostima. U slučaju neuspješne prijave, sustav korisnika upuće na ponavljanje unosa.

### 2.2.5. Dijagram klasa za prijavu u sustav

![Screenshot_11](https://user-images.githubusercontent.com/126589819/232319211-834576a0-f642-4b9e-aded-152551509918.png)


Dijagram klasa izrađen je prema prethodno opisanim konceptima kod dijagrama slijeda i aktivnosti. Iz navedenih dijagrama prepoznata je potreba za klasama koje su prezentirane, zajedno s njihovim atributima i metodama. Svaki korisnik sustava ima svoju ulogu u sustavu, one su menadžer i zaposlenik. Svaki od njih popunjavaju obrazac za prijavu koji komunicira sa sustavom. Dohvaćeni podaci se provjeravaju, te ukoliko su ispravni ostvaruje se veza s repozitorijem korisničkih podataka. Iz njega se dohvaćaju korisnički podaci za prijavljenog korisnika. Ukoliko baza podataka sustava ne postoji, nema smisla postojanje cijelog sustava, jer on neće moći funkcionirati.

## 2.3. Specifikacija slučaja korištenja - Kreiranje novog zahtjeva
### 2.3.1. Detaljna specifikacija
Naziv | Opis
-|-
Naziv | Kreiranje novog zahtjeva
Kratki opis | Nakon što se svaki zaposlenik uspješno prijavi u sustav s jedinstvenim korisničkim podacima, prezentiraju mu se sve mogućnosti prema njegovim ograničenjima. Pritiskom na gumb "Kreiraj novi zahtjev" zaposleniku se otvara obrazac koji je potrebno popuniti kako bi se uspješno kreirao novi kadrovski zahtjev. Svaki novi zahtjev sastoji se od dva obvezna polja. Prvo obvezno polje predstavlja razlog odsustva iz tvrtke. Prilikom popunjavanja ovoga polja, zaposlenik bira jednu od ponuđenih opcija iz padajućeg izbornika. Mogući razlozi za odsustvo već su detaljno razrađeni u prethodnim točkama. Drugo obavezno polje sastoji se od odabira vremenskog intervala u kojem zaposlenik neće biti dostupan. Ukoliko zaposlenik planira odsustvo na jedan dan, odabire samo jedan datum. Ako je potrebno izostati na više dana, zaposlenik odabire dva datuma kako bi naznačio interval odsutnosti. Nakon uspješnog popunjavanja, pritiskom na gumb "Kreiraj", sustav provjerama valjanost zahtjeva. Ukoliko je on potpun, pohranjuje se u bazu svih zahtjeva sa statusom "Zaprimljen" i čeka na daljnju obradu. Svaki zahtjev na popisu u sustavu sadrži redni broj koji se generira automatski od strane sustava, ime i prezime zaposlenika koji je podnio zahtjev, vrijeme kreiranja zahtjeva, razlog odsustva, odgovorna osoba za kontrolu zahtjeva, planirano vremensko razdoblje odsustva te trenutni status zahtjeva. Ako nisu popunjena sva polja, sustav upućuje korisnika na ponovni unos podataka. Svi kreirani zahtjevi nalaze se na popisu koji je vidljiv menadžerima. Oni zatim odlučuju o promjeni statusa zahtjeva. Svaki zaposlenik u bilo kojem trenutku može pratiti status predanog zahtjeva u sustavu. Osim menadžerima, ostalim zaposlenicima nisu vidljivi zahtjevi koje su predali drugi zaposlenci.
Sudionici | Zaposlenik
Okidači | Zaposlenik želi kreirati novi zahtjev za odsustvo.
Preduvjet | Zaposlenik je prijavljen u sustav.
Stanje sustava nakon uspješnog izvršenja | Kreiran je novi zahtjev za odsustvo te je isti pohranjen u sustav sa statusom "Zaprimljen".
Iznimke | Zaposlenik nije unio sve obvezne informacije prilikom kreiranja zahtjeva.
Stanje sustava nakon pojave iznimke | Zahtjev se nije uspješno kreirao
Standardni proces | (1) Zaposlenik pristupa opciji kreiranja novog zahtjeva u sustavu. <br> (2) Sustav prikazuje obrazac za kreiranje zahtjeva. <br> (3) Zaposlenik unosi odgovarajuće podatke u predviđena polja. <br> (4) Zaposlenik kreira zahtjev. <br> (5) Sustav pohranjuje zahtjev u bazu podataka. <br> (6) Sustav javlja poruku kako je zahtjev uspješno kreiran.
Alternativni procesi | (1-4) Isto kao u standardnom procesu. <br> (5') Sustav javlja poruku pogreške o praznim poljima obrasca. <br> (6') Novi zahtjev se nije uspješno kreirao. <br> (7') Sustav vraća korisnika na zaslon popunjavanja obrasca i naznačuje nepopunjena polja.
 

### 2.3.2. Skice zaslona uključene u kreiranje novog zahtjeva

![Screenshot_2](https://user-images.githubusercontent.com/126589819/232113585-6506132c-44a0-4d1b-af02-1533b1f75956.png)

### 2.3.3. Dijagram slijeda za kreiranje zahtjeva

![Screenshot_22](https://user-images.githubusercontent.com/126589819/232825158-72c2b8ba-dd82-499e-821a-d2903df1d34f.png)


Nakon uspješne prijave i ulaska u sustav, zaposlenik ima opciju kreiranja novog kadrovskog zahtjeva. To radi na način da pritisne gumb "Stvori novi zahtjev". Nakon te akcije otvara mu se obrazac za 2 obavezna polja: Razlog i razdoblje odsustva. Pritiskom na gumb "Kreiraj" uneseni podaci pohranjuju se u sustav, koji potom provjerava ispravnost unosa podataka i odlučuje hoće li zahtjev ostati trajno pohranjen u repozitorij kadrovskih zahtjeva ili ne, ovisno o ispravnosti unosa. Ukoliko su oba obvezna polja popunjena, odnosno ako su podaaci ispravni, sustav šalje poruku o pohrani podataka u repozitorij. Repozitorij vraća poruku o uspješnoj pohrani, unos u obrazac i pohrana samog obrasca je uspješna, te je samim time uspješno kreiran novi obrazac. U protivnom, ako podaci nisu ispravni, odnosno ako neko od polja nije popunjeno, komunikacija sa repozitorijem neće biti uspostavljena jer se zahtjev neće trajno pohraniti. U tom slučaju sustav će vratiti poruku greške, zahtjev se neće uspješno kreirati, a zaposlenik će biti upozoren kako nije popunio sva potrebna polja.

### 2.3.4. Dijagram aktivnosti za kreiranje zahtjeva

![Screenshot_19](https://user-images.githubusercontent.com/126589819/232817240-1db2ed07-33bc-4d4e-a1a1-6942b1897e59.png)



Zaposlenik nakon prijave u sustav ima opciju kreiranja novog zahtjeva, što je ujedno i temeljna funkcija sustava. Prilikom pritiska gumba "Stvori novi zahtjev", zaposleniku se otavara obrazac za kreiranje zahtjeva koji je potrebno popuniti. Nakon popunjavanja obrasca sustav dohvaća unesene podatke i provjerava potpunost unosa. Ukoliko su sva polja ispravno popunjena, nastavlja se s aktivnosti pohrane zahtjeva u repozitorij. Ako su neka polja ostala prazna, sustav zaposlenika upućuje na ponovno popunjavanje obrasca. Cjelovit, popunjen obrazac ulazi u aktivnost provjere ispravnosti podataka. Ako su podaci ispravni, sustav novokreiranom zahtjevu dodjeljuje status "Zaprimljen" i vraća poruku o uspješnom unosu i pohrani. U protivnom, neispravni podaci u obrascu znače da se on neće pohraniti u repozitorij te će sustav vratiti poruku greške. Nakon obrade zahtjeva sustav prikazuje rezultate pohrane te tada zaposlenik može pregledati svoj zahtjev pod uvjetom da je on ispravno kreiran.

### 2.3.5. Dijagram klasa za kreiranje zahtjeva

![Screenshot_12](https://user-images.githubusercontent.com/126589819/232319843-088ece11-84b6-496a-8eac-c8ab3c9c2163.png)
Koncpeti koji su razrađeni isti su kao kod prethodnih dijagrama. Prepoznata je potreba za određenim klasama, atributima i njihovim metodama kako bi se ostvarila ispravna interakcija te kako bi se funckionalnost pravilno izvršavala. Zaposlenik kreira kadrovski zahtjev putem obrasca koji dohvaća unesene podatke. Sustav za kreiranje zahtjeva preuzima iste podatke, provjerava njihovu ispravnost i pohranjuje ih u bazu podataka zahtjeva. Zahtjev će se pohraniti u bazu samo u slučaju kada je on u potpunosti ispravan.

## 2.4. Kompletan dijagram klasa

![Screenshot_13](https://user-images.githubusercontent.com/126589819/232323401-1ea64acc-9e76-426b-b16d-0347fd0c8210.png)

Kompletan dijagram klasa objedinjuje koncepete oba detaljno razrađena slučaja korištenja. Prikazano je kako početni dio rada u sustavu funkcionira pomoću komunikacije objekata i njihovih metoda. Nakon što korisnik sustava obavi prvu fazu, odnosno prijavu u sustav, nudi mu se mogućnost kreiranja novog zahtjeva (konkretno se odnosi na zaposlenika koji kreira novi kadrovski zahtjev).

## 2.5. Kompletan model podataka

![Screenshot_14](https://user-images.githubusercontent.com/126589819/232328790-60c14177-3174-4e2b-94b1-8574086c112d.png)

U kompletnom modelu podataka prikazani su svi entiteti od kojih se sastoje 2 prethodno razrađena slučaja korištenja. Način na koji funkcionira prijava u sustav i kreiranje novog zahtjeva već je detaljno opisano. Entitet "Aktivnost sustava" predstavlja način na koji sustav bilježi sve što se dogodilo. Prikazani su podaci o svakoj prijavi te svakoj akciji vezanoj za kadrovske zahtjeve.


## 2.6. Implementirani model podataka
![Screenshot_11](https://github.com/foivz/pi2023-zadace-dvidosic21/assets/126589819/f5796ce9-e0b1-4d41-99d0-86080362829a)

Prilikom izrade aplikacije bilo bi previše kompleksno implementirati prethodno napravljen model podataka
