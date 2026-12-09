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
- Novi tab „Kladionica“ vodi evidenciju uplata i isplata, sa dnevnim i mesečnim filtrima, pregledom/netom, grafikonom i izmenom ili brisanjem zapisa.
- U Podešavanjima taba Kladionica možeš podesiti mesečni limit uplata i dnevne/mesečne neto targete isplate. Kada uplata dostigne ili pređe limit, aplikacija prikazuje upozorenje i preporuku za pauzu. Evidencija ne blokira uplatu u stvarnoj kladionici.
- Tab Kladionica nije ponuđen za prikaz na početnom ekranu. Možeš ga dodatno sakriti kroz postojeće PIN podešavanje tabova.
- U Budžetu je izbor kategorija za grafikon skupljen; dodirni „Izaberi kategorije za grafikon“ da otvoriš ili zatvoriš čekboksove.

Kladionica je preuređena u kontrolnu tablu bez sportskih kategorija. Prikazuje početni budžet, ukupne uplate/isplate, trenutni saldo, bilans izabranog perioda i linijski grafikon kretanja salda. Početni budžet, limiti i ciljevi mogu se podesiti u sklopljenom odeljku; poslednje stavke mogu da se menjaju ili brišu.

Dodatna unapređenja:
- Početni ekran prikazuje samo zbir završenih zadataka i navika; uklonjena je lista današnjih zadataka i gornji brojač. Zbir postaje nežno zelen kada su sve današnje stavke završene. Buduće navike se ne računaju u današnji zbir.
- Budžet → Pregled po datumima sada ima izbor kalendara ili liste. Prikazuje dan u nedelji, zbir prihoda, troškova i razliku; izbor datuma otvara detaljne stavke tog dana.
- Kladionica ima isti izbor kalendara/liste, dnevne uplate, isplate, neto rezultat i prikaz ostvarenja targeta. Dnevni target se ispunjava kada su isplate umanjene za uplate tog dana jednake ili veće od targeta. Dnevni limit uplata je uklonjen; mesečni limit ostaje.
- Grafikon salda prikazuje označene vrednosti i skalu koja počinje od nule.

Ispravke nakon prethodne verzije:
- Podešavanje početnog ekrana ponovo prikazuje sve opcije. Ako je vezani tab sakriven, kartica ostaje skrivena dok se tab ne otključa PIN-om.
- Posle osvežavanja aplikacija uvek otvara Početni ekran.
- Kalendar Budžeta i Kladionice koristi svih sedam kolona širine telefona; iznosi u ćelijama su skraćeni radi čitljivosti, dok lista i detalji prikazuju pune iznose.
- Kružni grafikon Budžeta na uskom ekranu prikazuje grafikon iznad legende, bez prelivanja u stranu.
- Grafikon salda ima klizač i dugmad za zumiranje/udaljavanje, kao i dugme „Uklopi“ koje automatski prilagođava prikaz širini uređaja.

Popravke po poslednjem pregledu:
- Opcije Početnog ekrana ponovo su prikazane. Kartica vezana za tab sakriven PIN-om može se pripremiti, a njeno pojavljivanje ostaje blokirano dok tab ne otključaš PIN-om. Dodata je i direktna prečica do PIN podešavanja.
- Osvežavanje uvek vraća aplikaciju na Početni ekran.
- Mesečni kalendari Budžeta i Kladionice prilagođavaju se širini telefona; u kalendarskim ćelijama iznosi su skraćeni, a lista i detalji prikazuju pune iznose.
- Kružni grafikon Budžeta na telefonu slaže grafikon i legendu vertikalno da ne izlaze van kartice.
- Grafikon salda ima kontrolu za zumiranje/udaljavanje i automatsko uklapanje u širinu uređaja.

Pokretanje aplikacije je dodatno osigurano: početni HTML, završna inicijalizacija i browser `pageshow` događaj svi vraćaju aplikaciju na Početnu. Service worker keš je obnovljen da bi uređaji preuzeli ovu izmenu.

Ispravka početnog pregleda: nakon učitavanja DOM-a i pri `pageshow` događaju aplikacija ponovo iscrta Početnu, uključujući kartice unutar „Tvoj pregled“. Ovo pokretanje je odvojeno od ostalih početnih prikaza, pa njihova greška ne bi trebalo da ostavi pregled prazan.
