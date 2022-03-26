# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti pravljenja objave.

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
| 1        |                             | 
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario pravljenja objave

## Kratak opis

Srž aplikacije Blurr jesu objave. Pravljenje objave moguće je jedino za
prijavljene korisnike. Prilikom pravljenja objave, korisnik joj opciono
postavlja opis a obavezno nivo zamućenja i šifru kojom će drugi
korisnici moći da "otključaju" njegovu objavu.

## Tok događaja

### Prijavljeni korisnik pravi objavu

1.  Korisnik je na bilo kojoj stranici i pritiska "+" simbol (simbol za pravljenje nove objave) u traci za navigaciju
2.  Korisnik je preusmeren na stranicu za pravljenje objave
3.  Korisnik bira sliku iz svog fajl sistema prilikom čega mu se prikazuje pregled slike na stranici
4.  Korisnik unosi opis objave
5.  Korisnik unosi šifru kojom će drugi korisnici otključati objavu
6.  Korisnik bira nivo zamućenosti pomoću slajdera koji ima nenultu minimalnu vrednost u procentima prilikom čega se menja zamućenost slike u pregledu slike kako se nivo zamućenosti menja
7.  Nakon unosa obaveznih polja (slika i šifra) korisniku se omogućuje pritiskanje dugmeta "Create Post" nakon čega se korisnik preusmerava na pregled objave

### Neprijavljeni korisnik pravi objavu

Ukoliko neprijavljeni korisnik poseti stranicu za pravljenje objave,
automatski se preusmerava na stranicu za prijavu.

## Posebni zahtevi

Nema posebnih zahteva.

## Preduslovi

Da bi korisnik video dugme za pravljenje objave, mora biti prijavljen.
Da bi korisnik uspešno napravio objavu, prilikom pravljenja objave mora
bar uneti sliku i šifru.

## Posledice

Posledice pravljenja objave su njeno čuvanje u bazi i dodavanje u red za
pregled od strane administratora.
