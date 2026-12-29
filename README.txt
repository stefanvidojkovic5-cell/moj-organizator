MOJ ORGANIZATOR – NOVA VERZIJA

Sadržaj foldera:
- index.html: aplikacija
- manifest.webmanifest i sw.js: instalacija kao PWA i rad van mreže
- motivacione-poruke-365.json: komplet poruke
- icon-192.png i icon-512.png: ikonice iz tvoje slike

Pokretanje: raspakuj sve fajlove u isti folder i otvori index.html.
Zaglavlje sa ikonicom ostaje pri vrhu dok skroluješ. Na početnom ekranu možeš uključiti karticu „Smena Jovane danas“. Budžet je organizovan kroz padajući izbor oblasti. Podaci se čuvaju lokalno u pregledaču. Za instalaciju PWA i pouzdan offline rad aplikacija mora biti otvorena preko HTTPS adrese ili lokalnog servera; otvaranje direktno kao file:// ima ograničenja pregledača.

Reset svih podataka nalazi se u Podešavanjima. Zahteva prethodno uključen PIN aplikacije i briše sve podatke aplikacije sa ovog pregledača. Napravi rezervnu kopiju pre resetovanja ako želiš da sačuvaš podatke.

Pojedinačni troškovi sada imaju dugmad za izmenu (olovka) i brisanje (×) u nedavnim stavkama, mesečnoj istoriji i pregledu svih stavki. Brisanje traži potvrdu. Izmena čuva isti zapis i preračunava stanje računa.

Dodatno:
- U Budžet → Kategorije možeš da menjaš naziv i boju, kao i da brišeš kategorije. Ako obrišeš kategoriju koja se koristi, postojeće stavke se prebacuju u „Ostalo“ (ili „Nekategorisano“).
- Planirani trošak možeš da aktiviraš i pre planiranog datuma. Datum stvarnog troška ne može biti u budućnosti.
- Dugme × briše plan uz potvrdu.
- U pregledu računa se prikazuje posebna stavka „Rezervisano za planove“ sa ukupnim iznosom i brojem planova.

Navike podržavaju datum početka praćenja; stare navike zadržavaju svoje zabeležene dane. Putovanja su pododeljak u tabu „Želje / Putovanja“ i podržavaju više putovanja, prevoz i vreme polaska/povratka, plan puta, planirane i realizovane troškove, spisak za poneti i beleške.

U Podešavanjima možeš sakriti tabove. Za njihovo privremeno prikazivanje traži se PIN; povezane kartice i liste na početnom ekranu se takođe sakrivaju. Reset budžeta uvek otvara jasnu poruku; PIN je potreban za potvrdu, a ako nije podešen, dijalog nudi prečicu do podešavanja PIN-a.


Budžet sada nudi izbor stubičastog ili kružnog grafikona u pregledu kategorija. Odeljak „Pregled po datumima“ prikazuje mesečne prihode, troškove i razliku, grupisane po danima.

Nova verzija:
- U Budžetu je izbor kategorija za grafikon skupljen; dodirni „Izaberi kategorije za grafikon“ da otvoriš ili zatvoriš čekboksove.


Dodatna unapređenja:
- Početni ekran prikazuje samo zbir završenih zadataka i navika; uklonjena je lista današnjih zadataka i gornji brojač. Zbir postaje nežno zelen kada su sve današnje stavke završene. Buduće navike se ne računaju u današnji zbir.
- Budžet → Pregled po datumima sada ima izbor kalendara ili liste. Prikazuje dan u nedelji, zbir prihoda, troškova i razliku; izbor datuma otvara detaljne stavke tog dana.
- Grafikon salda prikazuje označene vrednosti i skalu koja počinje od nule.

Ispravke nakon prethodne verzije:
- Podešavanje početnog ekrana ponovo prikazuje sve opcije. Ako je vezani tab sakriven, kartica ostaje skrivena dok se tab ne otključa PIN-om.
- Posle osvežavanja aplikacija uvek otvara Početni ekran.
- Kalendar Budžeta koristi svih sedam kolona širine telefona; iznosi u ćelijama su skraćeni radi čitljivosti, dok lista i detalji prikazuju pune iznose.
- Kružni grafikon Budžeta na uskom ekranu prikazuje grafikon iznad legende, bez prelivanja u stranu.
- Grafikon salda ima klizač i dugmad za zumiranje/udaljavanje, kao i dugme „Uklopi“ koje automatski prilagođava prikaz širini uređaja.

Popravke po poslednjem pregledu:
- Opcije Početnog ekrana ponovo su prikazane. Kartica vezana za tab sakriven PIN-om može se pripremiti, a njeno pojavljivanje ostaje blokirano dok tab ne otključaš PIN-om. Dodata je i direktna prečica do PIN podešavanja.
- Osvežavanje uvek vraća aplikaciju na Početni ekran.
- Mesečni kalendar Budžeta prilagođava se širini telefona; u kalendarskim ćelijama iznosi su skraćeni, a lista i detalji prikazuju pune iznose.
- Kružni grafikon Budžeta na telefonu slaže grafikon i legendu vertikalno da ne izlaze van kartice.
- Grafikon salda ima kontrolu za zumiranje/udaljavanje i automatsko uklapanje u širinu uređaja.

Pokretanje aplikacije je dodatno osigurano: početni HTML, završna inicijalizacija i browser `pageshow` događaj svi vraćaju aplikaciju na Početnu. Service worker keš je obnovljen da bi uređaji preuzeli ovu izmenu.

Ispravka početnog pregleda: nakon učitavanja DOM-a i pri `pageshow` događaju aplikacija ponovo iscrta Početnu, uključujući kartice unutar „Tvoj pregled“. Ovo pokretanje je odvojeno od ostalih početnih prikaza, pa njihova greška ne bi trebalo da ostavi pregled prazan.


Uklonjena funkcija Kladionica. Pri prvom učitavanju ove verzije brišu se samo njeni ranije sačuvani podaci; ostali podaci aplikacije ostaju sačuvani.

Nedeljni pregled je dodat na Početni ekran. Prikazuje zbir završenih zadataka i navika, smene po danima, kao i dnevne i nedeljne prihode, troškove i razliku. Strelicama možeš pregledati prethodnu i narednu nedelju, a karticu uključiti ili isključiti u „Prilagodi početni ekran“.

Podsetnici: dozvoli obaveštenja u pregledaču/Android aplikaciji. U browser PWA verziji podsetnik se proverava dok je aplikacija otvorena ili ponovo otvorena; pouzdane obaveštenja kada je aplikacija zatvorena zahtevaju push servis na serveru. Preko HTTPS-a otvori „Bitni datumi“ → „Uključi podsetnike“ i potvrdi sistemski zahtev. Ako je dozvola ranije blokirana, promeni je u podešavanjima sajta/pregledača.

Budžet ima opcionu kratku navigaciju „Pregled / Kategorije / Istorija / Planovi“ ispod brzog unosa. Možeš je isključiti u Podešavanjima → Brzi meni u Budžetu. Postojeći padajući izbor oblasti ostaje dostupan; u Istoriji biraš između liste stavki i pregleda po datumima.

Budžet ima veći raspoloživi iznos, račune i rezervisane planove na vrhu, brze trošak/prihod/transfer radnje, mesečni zbir i tri poslednje stavke. Podešavanja računa, kategorija i reset su sklopljeni pod „Upravljanje budžetom“. Donja navigacija na telefonu može da sadrži do pet tabova; redosled se bira u Podešavanjima po pozicijama.


Valute u Budžetu: pri unosu troška, prihoda, planiranog troška, štednje i početnog stanja možeš izabrati RSD ili EUR (RSD je podrazumevan). Podaci se čuvaju preračunati u RSD, pa se ukupni iznosi računaju zajedno. Prekidačem „Prikaz“ na vrhu Budžeta biraš da li će se iznosi prikazivati u RSD ili EUR. Kurs menjaš u Budžet → Upravljanje budžetom; početna vrednost je 117,5 RSD za 1 EUR.


Vizuelno osveženje: Početna i svi tabovi osim Budžeta imaju topliju krem pozadinu, mint i breskvaste akcente, mekše kartice i jasniju hijerarhiju. Poruke dana imaju posebno istaknutu pozadinu. Izmene su vizuelne i čuvaju postojeće funkcije i podatke. Tamna tema ostaje podržana.


Na tabovima Zadaci, Ciljevi, Navike i Bitni datumi najpre se prikazuje pregled. Dugme za dodavanje otvara sklopljeni obrazac, a slanje unosa zatvara obrazac. Zadaci prikazuju dnevni napredak, a ciljevi procenat napretka u kružnom prikazu.


Pregled pre unosa: u Zadacima, Ciljevima, Navikama, Bitnim datumima, Kupovini, Beleškama, Željama/Putovanjima i Zajedno najpre se vide postojeći podaci; dugme ispod otvara obrazac za novi unos. Bitni datumi su redom prikazani kao kalendar, predstojeći događaji i podsetnici. U Kupovini se kategorije (Namirnice, Dom, Ostalo) mogu dodavati, preimenovati i brisati; pri brisanju kategorije stavke se čuvaju i prebacuju u preostalu kategoriju.


Pregled pre unosa je sada primenjen i na Kupovinu, Beleške, Želje/Putovanja i Zajedno. U Kupovini se stavke grupišu po prilagodljivim kategorijama Namirnice, Dom i Ostalo; kategorije se dodaju, preimenuju ili brišu, a stavke se pri brisanju premeštaju u preostalu kategoriju. Bitni datumi prikazuju kalendar, predstojeće događaje, zatim podsetnike i sklopljeni obrazac za unos.
