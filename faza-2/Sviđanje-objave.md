# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti sviđanja objave.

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
| 1        |Šta se dešava ukoliko korisnik označava za sviđanje objavu koju originalni postavljač u tom trenutku briše?| Računa se na to da neki deo sistema (baza podataka ili veb server) vodi računa o tome.
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario sviđanja objave

## Kratak opis

U zavisnosti od uloge koje ima, korisnik može označiti objavu za
sviđanje. Ukoliko korisnik nije prijavljen (tj. gost je) ne može
označiti objavu za sviđanje i preusmeren je na formu za prijavljivanje.
Prijavljeni korisnik, bez obzira na to da li je otključao sliku ili ne,
može je označiti za sviđanje.

## Tok događaja

### Prijavljeni korisnik označava objavu za sviđanje

1.  Korisnik pritiska srce - simbol za označavanje sviđanja na objavi koja mu se sviđa
2.  Ažurira se status sviđanja objave

### Neprijavljeni korisnik označava objavu za sviđanje

Isto kao i u scenariju *Prijavljeni korisnik označava za sviđanje
objavu* i dodatno:

2. Neprijavljeni korisnik je preusmeren na formu za prijavljivanje
3.  Nakon prijave, korisnik se automatski vraća na objavu koju je želeo da označi za sviđanje. Nadalje je sve isto kao u scenariju *Prijavljeni korisnik označava objavu za sviđanje*

## Posebni zahtevi

Nema posebnih zahteva.

## Preduslovi

Da bi korisnik mogao označiti da mu se objava sviđa potrebno je da bude prijavljen.

## Posledice

Posledice označavanja objave za sviđanje su ažuriranje baze podataka i
prikaza novog broja sviđanja za tu objavu.
