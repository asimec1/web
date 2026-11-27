# LEGO Harry Potter — izrada weba uz AI

Ove promptove koristite **nakon što završite i spremite vlastiti pokušaj**. Namijenjeni su usporedbi vlastite upute s detaljno zadanim zahtjevom.

## Cilj

Referentni rezultat: [LEGO Harry Potter — ciljni web](https://work2.eburza.hr/nastava/web/).

Izradite filmski oblikovan studentski web s dostavljenim LEGO Harry Potter bannerom, službenim snimkama igre, galerijom i demonstracijskim obrascem. Koristite HTML i CSS.

![Ciljni izgled početne stranice](prikazi/pocetna-racunalo.webp)

- [Početna na mobitelu](prikazi/pocetna-mobitel.webp)
- [Galerija](prikazi/galerija-racunalo.webp)
- [Kontakt](prikazi/kontakt-racunalo.webp)

## Priprema

1. Sačuvajte svoj projekt, vlastite promptove i snimke prvog rezultata.
2. Napravite novu mapu za usporednu verziju. U nju kopirajte mapu `slike` iz ovog repozitorija.
3. Otvorite novi razgovor u Gemini ili ChatGPT. Za usporedbu po mogućnosti koristite isti alat i model.
4. Primijenite tri prompta redom. Kod iz odgovora spremite u editor i otvorite u pregledniku.
5. Ako AI može primiti sliku, priložite ciljni prikaz. Ako ne može, koristite detaljan opis iz prompta.

Ne treba ponovno generirati slike. Koristite dostavljeni banner i službene snimke iz mape `slike`. AI upisuje njihove relativne putanje u HTML. Ovaj postupak ne zahtijeva API ključ.

### Konačna struktura projekta

```text
lego-harry-potter/
├── index.html
├── galerija.html
├── kontakt.html
├── hvala.html
├── style.css
└── slike/
    ├── favicon.svg
    ├── favicon.png
    ├── banner.webp
    ├── naslov-igre.png
    ├── prizor-1.webp
    ├── prizor-2.webp
    ├── prizor-3.webp
    └── prizor-4.webp
```

Kopirajte samo kôd iz odgovora. Datoteka mora biti `index.html`, a ne `index.html.txt`. AI rezultat može varirati i uz isti prompt. Konačnu ispravnost provjeravate sami.

## Prompt 1: HTML struktura početne stranice

Kopirajte cijeli sljedeći blok. Sav sadržaj potreban za izradu uključen je u ovu poruku.

```text
Ti si mentor za HTML i CSS. Izradi HTML strukturu početne stranice studentskog projekta LEGO Harry Potter Collection. Cilj je prikaz iz priloga. Ako ne možeš vidjeti prilog, koristi sve tekstualne zahtjeve iz ove poruke.

Koristi samo HTML5. U ovom koraku ne piši CSS ni JavaScript. Bez frameworka, biblioteka, CDN-a i instalacije paketa. Vrati cijeli index.html u jednom bloku koda. Nemoj izostavljati dijelove datoteke.

Korijenski html ima lang="hr". U head uključi UTF-8, viewport, opis stranice, naslov Početna | LEGO Harry Potter i poveznicu na budući style.css. Dodaj favicon slike/favicon.svg te PNG alternativu slike/favicon.png (32 x 32 px). U body koristi header, nav s ul/li, main, section, article, figure/figcaption i footer. Jedan h1 po stranici i logični h2/h3 podnaslovi. Dodaj poveznicu za preskakanje na glavni sadržaj.

U podnožju obavezno navedi: Izradio: Alen Šimec, PhD, uz pomoć AI-ja. Primjer za studente.

Složi početnu stranicu ovim redom: zaglavlje i navigacija; cijeli banner; uvodni tekst i dvije poveznice; sekcija O kolekciji s dvije kartice; pregled galerije s dvama prizorima; završni poziv na kontakt; podnožje. Banner slike/banner.webp ima dimenzije 1667 x 821. Sve snimke prizor-1.webp do prizor-4.webp imaju dimenzije 1200 x 678. Opisi, naslovi, redoslijed i odredišta poveznica navedeni su niže. Slike imaju smislene alt tekstove. Banner se ne generira ponovno. Koristi dostavljene slike iz lokalne mape slike.

Koristi ove klase gdje odgovaraju: wrap, site-header, header-inner, wordmark, wordmark-top, wordmark-bottom, project-label, hero-banner, intro, intro-copy, section, eyebrow, lead, actions, button, text-link, section-heading, collection, chapter-grid, chapter-card, chapter-copy, scene-grid, scene-card, scene-image, callout, callout-inner, site-footer, footer-grid, footer-bottom. Zadrži id="kolekcija" na sekciji o igrama.

Glavna navigacija ima Početna (index.html), O igri (index.html#kolekcija), Galerija (galerija.html) i Kontakt (kontakt.html). Aktivna stranica ima aria-current="page". Vanjske poveznice otvaraju se u novoj kartici uz rel="noopener". Ne izmišljaj cijene, ocjene, recenzije, datume ni dodatne funkcije. Nemoj prikazati stranicu kao službeni WB ili LEGO web.

Nakon koda ukratko objasni pet korištenih HTML elemenata. Navedi što student treba provjeriti. Ne tvrdi da si pokrenuo preglednik ako nisi.

TOČAN SADRŽAJ ZA SVE STRANICE:
Zajednički tekstovi i sadržaj:

Zaglavlje: LEGO HARRY POTTER / C O L L E C T I O N
Navigacija: Početna, O igri, Galerija, Kontakt.
O igri vodi na index.html#kolekcija. Aktivna stranica ima aria-current="page".
Oznaka: Studentski projekt.

POČETNA
Ispod zaglavlja nalazi se banner.webp preko cijele širine, najviše 1440 px, u izvornom omjeru 1667:821. Bez rezanja slike, prekrivanja logotipa ili teksta preko slike.
Uvodna oznaka: LEGO Harry Potter Collection.
H1 u dva retka: Sedam godina. / Jedna čarolija.
Drugi redak je zlatan i kurzivan.
Tekst: Vrati se u Hogwarts s Harryjem, Hermionom i Ronom. Istraži svijet u kojem se poznata priča susreće s maštom LEGO kockica.
Poveznice: Upoznaj kolekciju (#kolekcija), Službena stranica igre (WB Games).

Sekcija id="kolekcija":
Oznaka: O kolekciji.
H2: Dva poglavlja. Isti čarobnjački svijet.
Tekst: Collection objedinjuje igre LEGO Harry Potter: Years 1–4 i Years 5–7. Od prvih školskih dana do završnih pustolovina.
Prva kartica: prizor-4.webp; oznaka Years 1–4; naslov Prvi koraci u Hogwartsu; opis Upoznaj čarobnjački svijet kroz prve četiri godine Harryjeve priče.; poveznica Istraži prizore na galerija.html#prizori.
Druga kartica: prizor-1.webp; oznaka Years 5–7; naslov Priča se nastavlja; opis Prati kasnije godine i završnicu pustolovine u LEGO izdanju.; poveznica Usporedi igre na galerija.html#usporedba.

Pregled galerije:
Oznaka: Prizori iz igre.
H2: Svijet koji vrijedi istražiti.
Poveznica: Otvori cijelu galeriju.
Prikazati prizore 2 i 3 iz popisa ispod.

Završni poziv:
Oznaka: Tvoja ideja.
H2: Koji bi prizor ti odabrao?
Tekst: Predloži temu za sljedeću studentsku stranicu.
Poveznica: Predloži temu na kontakt.html.

GALERIJA
Oznaka: Galerija.
H1: Čarolija je / u detaljima.
Tekst: Četiri prizora iz LEGO Harry Potter Collection. Odaberi sliku i istraži je u većem prikazu.
Sekcija sa slikama ima id="prizori".
Redoslijed prizora u galeriji: 4, 2, 3, 1.

Prizori (datoteka; kategorija; naslov; opis):
prizor-4.webp; Let i pustolovina; Iznad igrališta; Metle, visina i poznati likovi. Pogled na čarobnjački svijet iz druge perspektive.
prizor-2.webp; Istraživanje; Tajne ispod dvorca; Mračni hodnici, skriveni prolazi i susreti koji ostaju u sjećanju.
prizor-3.webp; Svijet igre; Neobična mjesta; Svaka lokacija donosi novu atmosferu i detalje koje vrijedi istražiti.
prizor-1.webp; Akcija; Dvoboj čarolijama; Čarobni štapići i svjetlosni efekti u jednom od dramatičnih prizora igre.

Opis slike 4: LEGO Harry i drugi učenik na metlama iznad igrališta.
Opis slike 2: Velika zelena LEGO zmija u kamenoj podzemnoj dvorani.
Opis slike 3: Neobična kamena kuća s LEGO ukrasima i zmajevima na nebu.
Opis slike 1: LEGO Harry i Voldemort u dvoboju čarolijama među ruševinama.

Ispod galerije navesti izvor: službena stranica WB Games, s poveznicom.
Sekcija tablice ima id="usporedba".
Oznaka: Kolekcija na jednom mjestu.
H2: Koji dio priče istražuješ?
Caption: Igre uključene u LEGO Harry Potter Collection.
Stupci: Igra / Razdoblje priče / Dio kolekcije.
Redak 1: LEGO Harry Potter: Years 1–4 / 1.–4. godina / Da.
Redak 2: LEGO Harry Potter: Years 5–7 / 5.–7. godina / Da.

KONTAKT
Oznaka: Kontakt.
H1: Tvoja sljedeća / čarolija.
Tekst: Koji bi dio ovog svijeta pretvorio u vlastitu web-stranicu? Opiši temu i ideju za njezin izgled.
Poster: naslov-igre.png, izvorni omjer 213:320.
Tekst uz poster: Hogwarts, čarolije ili nova galerija? Dobra stranica počinje jasnom idejom.
Napomena: Demonstracijski obrazac za nastavu. Podaci se ne šalju niti spremaju. Koristi izmišljene podatke.
Naslov obrasca: Predloži temu.
Polja: Ime, E-mail, Tema stranice, Koji dio kolekcije biraš?, Tvoja ideja.
Select teme: Odaberi temu, Hogwarts, Čarolije, Likovi, Galerija.
Radio grupa: Years 1–4 i Years 5–7.
Checkbox: Želim pratiti nove studentske projekte (demo).
Gumb: Provjeri obrazac.
Tekst ispod gumba: Preglednik provjerava unos. Slijedi demonstracijska završna stranica.

HVALA.HTML
Oznaka: Demonstracija obrasca.
H1: Ideja je spremna / za sljedeći korak.
Tekst: Preglednik je prihvatio format obaveznih polja. Ovaj projekt nema poslužiteljsku obradu: podaci nisu poslani niti spremljeni.
Poveznica: Povratak na obrazac.

PODNOŽJE
LEGO Harry Potter.
Čarobnjački svijet. Ispričan kockicama.
Veze: Galerija, Kontakt, WB Games.
Autorstvo: Izradio: Alen Šimec, PhD, uz pomoć AI-ja. Primjer za studente.
Napomena: Neslužbeni studentski projekt iz HTML-a i CSS-a.
Izvori: Banner: dostavljeni promotivni materijal. Snimke igre: WB Games. LEGO i Harry Potter pripadaju svojim nositeljima prava.

Službena poveznica: https://warnerbrosgames.com/game/LEGO-harry-potter-collection
Sve slikovne datoteke nalaze se u lokalnoj mapi slike.

```

Spremite `index.html`. Zasad provjerite strukturu i sadržaj. Galerija i kontakt proradit će nakon trećeg koraka.

## Prompt 2: CSS i responzivnost

Kopirajte cijeli sljedeći blok. Nastavite u istom razgovoru uz trenutačne datoteke. Ako nisu dostupne, priložite ih ili zalijepite njihov cijeli sadržaj.

```text
Nastavi nad priloženim index.html iz prvog koraka. Uredi studentski LEGO Harry Potter web prema ciljnom prikazu. Sadržaj i poveznice zadrži. Ako nemaš trenutačni cijeli HTML, najprije ga zatraži.

Radi samo vanjski CSS i, ako je nužno, male izmjene HTML-a. Bez JavaScripta, frameworka, CDN-a, vanjskih fontova i instalacije paketa. Vrati cijeli style.css. Ako promijeniš HTML, zatim vrati i cijeli index.html te objasni razlog.

Vizualni smjer: tamni filmski izgled, veliki promotivni banner i zlatni naglasci. Definiraj :root varijable: --bg:#0b0d19, --surface:#121624, --surface-light:#1a2031, --gold:#e3c181, --text:#f5f0e7, --muted:#b8bdcb, --line:#30364a, --focus:#bba3ff. Osnovni tekst je Arial, Helvetica, sans-serif, 16px i line-height 1.7. Naslovi su Georgia, Times New Roman, serif, bez podebljanja, line-height 1.1. H1 koristi clamp(2.9rem,5.6vw,5.2rem). Naglašeni drugi redak h1 je zlatan i kurzivan.

Primijeni box-sizing:border-box. Omotač je najviše 1180px, centriran, s bočnim razmakom 32px. Sekcije imaju padding 80px po okomici. Tamno zaglavlje je sticky, visoko oko 92px, s tankim donjim rubom. Raspored zaglavlja napravi Flexboxom: naziv lijevo, navigacija u sredini, oznaka Studentski projekt desno. Aktivna poveznica ima zlatnu donju crtu. Sekundarni redak naziva glasi C O L L E C T I O N.

Banner je neposredno ispod zaglavlja, preko cijele dostupne širine, najviše 1440px. Koristi običan img, width:100%, height:auto i izvorni omjer 1667:821. Prikaži cijelu sliku. Ne koristi rezanje s object-fit:cover, ne prekrivaj logotip ni likove i ne stavljaj novi naslov preko bannera.

Ispod bannera uvod ima dva jednaka stupca s razmakom 90px: h1 lijevo, tekst i poveznice desno. Glavna poveznica izgleda kao zlatni gumb s tamnim tekstom. Sekcija O kolekciji ima malo svjetliju podlogu i dvije kartice u Gridu, razmak 30px. Svaka kartica ima široku snimku igre iznad sadržaja. Pregled galerije također ima dva stupca, sliku iznad naslova i opisa, bez dodatnih ukrasnih okvira. Poziv na kontakt ima diskretan ljubičasti gradijent. Podnožje je tamnije od glavne podloge.

Slike se prilagođavaju širini i zadržavaju omjer. Ne povećavaj svjetlinu službenih snimki i ne generiraj nove slike. Oznake sekcija imaju 14px, zlatnu boju i razmak slova. Tijelo teksta mora ostati čitljivo i kontrastno.

Do 1000px sakrij samo oznaku Studentski projekt u zaglavlju i smanji razmake između stupaca na 40px. Do 760px omotač ima bočne razmake 18px, sekcije padding 48px, zaglavlje postaje dva retka, uvod jedan stupac, naslov sekcije i prateći tekst slažu se jedan ispod drugog. Do 560px sve kartice prelaze u jedan stupac. Navigacija ostaje vidljiva bez hamburgera. Postavi scroll-padding-top zbog sticky zaglavlja. Ne skrivaj problem prelijevanja s overflow-x:hidden.

Dodaj hover i jasno vidljiv :focus-visible za poveznice i kontrole. Poštuj prefers-reduced-motion. Provjera treba obuhvatiti širine 390, 768 i 1440px, čitljivost i cijeli prikaz bannera. Nakon koda objasni razliku između Flexboxa i Grida na ovom primjeru. Testove koje nisi proveo navedi kao upute studentu.

```

Spremite `style.css` uz HTML. Provjerite učitavanje bannera u cijelosti i preslagivanje sadržaja pri sužavanju prozora.

## Prompt 3: Galerija i kontaktni obrazac

Kopirajte cijeli sljedeći blok. Nastavite u istom razgovoru uz trenutačne datoteke. Ako nisu dostupne, priložite ih ili zalijepite njihov cijeli sadržaj.

```text
Nastavi nad priloženim index.html i style.css. Dovrši studentski LEGO Harry Potter projekt stranicama galerija.html, kontakt.html i hvala.html. Zadrži dizajn, sadržaj, slike i postojeće poveznice. Ako nemaš trenutačne cijele datoteke, zatraži ih. Koristi samo HTML5 i CSS, bez JavaScripta, frameworka i poslužitelja.

Vrati po jednu cjelovitu datoteku u svakom odgovoru. Počni s galerija.html. Nakon nje pričekaj poruku DALJE. Zatim redom vrati kontakt.html, hvala.html i cjelovit dopunjeni style.css. Ne izostavljaj stare stilove i ne vraćaj samo dijelove datoteka.

Na svim stranicama koristi zajedničko zaglavlje i podnožje s istim odredištima kao na početnoj. Označi aktivnu navigacijsku poveznicu aria-current="page". Na hvala.html nijedna poveznica glavne navigacije nije aktivna. Svaka stranica ima jedan h1, lang="hr", UTF-8 i viewport.

GALERIJA: H1 je Čarolija je / u detaljima. Sekcija sa slikama ima id="prizori". Prikaži točno četiri snimke iz mape slike redom prizor-4.webp, prizor-2.webp, prizor-3.webp, prizor-1.webp. Svaka ima figure, smislenu alt oznaku i figcaption s kategorijom, naslovom i opisom iz zajedničkog sadržaja prvog prompta. Svaka slika otvara istu veću datoteku u novoj kartici uz rel="noopener". Mreža ima dva stupca, a do 560px jedan. Navedi WB Games kao izvor snimki s poveznicom na službenu stranicu.

Ispod galerije napravi sekciju id="usporedba" s naslovom Koji dio priče istražuješ? i tablicom. Caption: Igre uključene u LEGO Harry Potter Collection. Koristi thead, tbody i th sa scope. Stupci su Igra / Razdoblje priče / Dio kolekcije. Redak 1: LEGO Harry Potter: Years 1–4 / 1.–4. godina / Da. Redak 2: LEGO Harry Potter: Years 5–7 / 5.–7. godina / Da. Tablica smije imati vlastiti vodoravni pomak na uskom prikazu. Cijela stranica ne smije prelijevati.

KONTAKT: H1 je Tvoja sljedeća / čarolija. Lijevo su uvodni tekst, poster slike/naslov-igre.png i napomena o demonstraciji. Poster je 213 x 320 px, prikazan približno 145px široko bez izobličenja. Desno je obrazac u malo svjetlijem tamnom okviru s naslovom Predloži temu. Do 760px sve prelazi u jedan stupac.

U obrascu poveži label i id. Ime i e-mail su obavezni; e-mail ima type="email". Select Tema stranice ima Odaberi temu, Hogwarts, Čarolije, Likovi, Galerija. Fieldset i legend Koji dio kolekcije biraš? sadrže radio gumbe Years 1–4 i Years 5–7 s istim name="razdoblje". Prvi je početno odabran. Tvoja ideja je textarea, required, minlength="10", maxlength="1000". Dodaj neobavezni checkbox Želim pratiti nove studentske projekte (demo). Gumb glasi Provjeri obrazac. Svi tekstovi su u zajedničkom sadržaju prvog prompta.

Obrazac je samo HTML demonstracija s method="get" i action="hvala.html". Na ime, e-mail i poruku nemoj dodavati name jer se ti unosi u ovoj vježbi ne trebaju pojaviti u URL-u. Radio grupa može slati oglednu vrijednost razdoblja. Jasno napiši da se koriste izmišljeni podaci i da se poruke ne šalju niti spremaju. Nemoj stvarati dojam stvarnog slanja ili prijave na novosti.

HVALA.HTML: H1 je Ideja je spremna / za sljedeći korak. Objasni da je preglednik prihvatio format obaveznih polja, ali ovaj projekt nema poslužiteljsku obradu i podaci nisu poslani ni spremljeni. Dodaj povratak na kontakt.html.

Za polja koristi tamnu podlogu, svijetli tekst, vidljive rubove i fokus. Select ima uvučenu oznaku za otvaranje. Osiguraj pristup tipkovnicom i čitljive oznake. Na kraju navedi provjeru svih poveznica, slika, četiri prizora, tablice i obrasca: prazan unos, neispravan e-mail i valjan unos. Provjeri 390, 768 i 1440px. Objasni što provjerava preglednik, a što bi zahtijevalo poslužitelj. Ne tvrdi da si proveo testove koje nisi pokrenuo.

```

Nakon svake spremljene datoteke napišite `DALJE`. Redoslijed je `galerija.html`, `kontakt.html`, `hvala.html`, zatim cijeli dopunjeni `style.css`.

## Prompt za popravak

Zamijenite tekst u uglatim zagradama prije slanja:

```text
Pri širini [broj] px pojavljuje se problem: [točan opis].
Očekujem [željeno ponašanje], a sada dobivam [stvarno ponašanje].
Prilažem [datoteke i/ili snimku].
Pronađi uzrok i predloži najmanju potrebnu izmjenu. Navedi datoteku i mjesto izmjene.
Objasni zašto izmjena rješava problem. Zadrži ostali sadržaj i funkcije.
Ako nemaš dovoljno podataka, prvo ih zatraži. Ne tvrdi da si testirao preglednik ako nisi.
```

## Završna provjera

- [ ] Sve stranice imaju jedan h1, UTF-8, `lang="hr"` i `viewport`.
- [ ] Navigacija i unutarnje poveznice vode na ispravna mjesta.
- [ ] Banner prikazuje cijelu sliku, uključujući likove i logotip.
- [ ] U galeriji su četiri službene snimke s opisima i većim prikazom.
- [ ] Tablica ima caption, zaglavlja i dva retka o igrama.
- [ ] Stranica je čitljiva na 390, 768 i 1440 px.
- [ ] Tipkovnicom se može doći do svih poveznica i polja.
- [ ] Prazan obrazac i neispravan e-mail zaustavljeni su provjerom preglednika.
- [ ] Valjan unos otvara demonstracijsku završnu stranicu.
- [ ] Nema tvrdnje o stvarnom slanju ili spremanju poruke.
- [ ] Početna stranica radi i nakon zadnje dopune CSS-a.

Obrazac isprobavajte izmišljenim podacima. Usporedite vlastiti i pripremljeni prompt: sadržaj zahtjeva, izgled na računalu, mobilni prikaz i funkcionalnost. Objasnite tri razlike i jedan vlastiti popravak u kodu.

## Predaja

Predajte konačne HTML i CSS datoteke, vlastite promptove, snimke oba pokušaja i kratku usporedbu. Budite spremni objasniti predani kôd.

## Izvori sadržaja i slika

Opis kolekcije i četiri snimke igre preuzeti su sa [službene WB Games stranice](https://warnerbrosgames.com/game/LEGO-harry-potter-collection). Banner je dostavljeni promotivni materijal. Poster također potječe sa službene stranice. Izvorne poveznice nalaze se u [IZVORI_SLIKA.md](IZVORI_SLIKA.md).

Ovo je neslužbeni studentski projekt za vježbu HTML-a i CSS-a. U podnožju zadržite autorstvo, napomenu o uporabi AI-ja i izvore slika.
