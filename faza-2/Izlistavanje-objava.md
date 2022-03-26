# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti izlistavanja objava.

## Namena dokumenta i ciljne grupe

Dokument je namenjen svim članovima projektnog tima i asistentima na
predmetu kao klijentima aplikacije koja se izrađuje.

## Reference

1.  [Projektni zadatak](https://github.com/KockaAdmiralac/PSI/wiki/Nacrt-projektnog-zadatka)
2.  [Uputstvo za pisanje specifikacije scenarija upotrebe funkcionalnosti](http://si3psi.etf.rs/materijali/projekat/faza2/Uputstvo_za_predaju_SSU_i_prototipa.pdf)
3.  Guidelines -- Use Case, Rational Unified Process 2000
4.  Guidelines -- Use Case Storyboard, Rational Unified Process 2000

## Otvorena pitanja
|Redni broj|Opis                         |Rešenje
|----------|-----------------------------|-------------------------------
| 1        | Šta bi još bilo prikladno prikazati na glavnoj strani sajta osim objava? | Moguće je prikazivati predloge za praćenje drugih korisnika, kao i servisne informacije i sl.
| 2        | Kako privući goste da otvore nalog? | 
| 3        |                             | 
| 4        |                             | 

# Scenario izlistavanja objava

## Kratak opis

Glavna strana sa izlistavanjem objava (u daljem tekstu "glavna strana")
predstavlja centar interakcije korisnika sa platformom. Korisnik dobija
prikaz objava korisnika koje prati, a ukoliko ne prati nijednog
korisnika, dobija predloge koga da zaprati.

## Tok događaja

### Neprijavljeni korisnik (gost) pristupa glavnoj strani

1.  Korisnik biva preusmeren na stranicu za prijavu

### Prijavljeni korisnik koji ne prati nijedan nalog pristupa glavnoj strani

1.  Korisnik dobija predloge naloga koje bi ga interesovali u obliku mreže, gde je svaki nalog u mreži predstavljen profilnom slikom i nazivom naloga i sortiran po broju pratioca naloga opadajuće
2.  Korisnik pristupa stranicama naloga klikom na naziv ili na profilnu sliku naloga, i biva upućen na stranu samog naloga kojeg je izabrao

### Prijavljeni korisnik koji prati barem jedan nalog pristupa glavnoj strani

1.  Korisnik pri učitavanju strane dobija spisak najskorijih objava od korisnika koje prati
2.  Korisnik može da interaguje sa objavama, kako je to opisano u odgovarajućim specifikacijama scenarija upotrebe
3.  Ukoliko postoji više od 5 objava, učitava se prvih 5 i pri skrolovanju do dna stranice se učitava još maksimalno 10 objava, sve dok ne ponestane objava koje se mogu prikazati

## Posebni zahtevi

Pošto je učitavanje pregleda sa velikim brojem objava zahtevno po
serverske resurse, uzet je pristup *beskonačnog skrolovanja* stranice,
gde se pri dolasku do dna stranice dodatno učitava još objava.

## Preduslovi

Korisnik mora da ima nalog i bude prijavljen da bi prilagodio svoj
pregled objava sa objavama korisnika koje prati. Korisnik mora da ne
prati nikoga da bi dobijao početne predloge o praćenju.

## Posledice

Posledice korisničke interakcije sa objavama su detaljno opisane u
odgovarajućim specifikacijama scenarija upotrebe.
