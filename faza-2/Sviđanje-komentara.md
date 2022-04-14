# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti sviđanja komentara.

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
| 1        |Šta se dešava ukoliko korisnik označava za sviđanje komentar koji originalni postavljač u tom trenutku briše, ili se cela objava briše?| Računa se na to da neki deo sistema (baza podataka ili veb server) vodi računa o tome.
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario sviđanja komentara

## Kratak opis

U zavisnosti od uloge koje ima, korisnik može označiti komentar za
sviđanje. Ukoliko korisnik nije prijavljen (tj. gost je) ne može
označiti komentar za sviđanje i preusmeren je na formu za
prijavljivanje. Prijavljeni korisnik, bez obzira na to da li je
otključao sliku ili ne, može označiti za sviđanje i cenzurisani i
necenzurisani komentar.

### Prijavljeni korisnik označava za sviđanje komentar

1.  Korisnik klikće srce - simbol za označavanje sviđanja na komentaru koji želi da komentariše
2.  Ažurira se status sviđanja komentara, pored *Reply* dugmeta

### Neprijavljeni korisnik označava komentar za sviđanje

Isto kao i u scenariju *Prijavljeni korisnik označava za sviđanje
komentar* i dodatno:

2. Neprijavljeni korisnik je preusmeren na formu za prijavljivanje
3.  Nakon prijave, korisnik se automatski vraća na objavu na kojoj je želeo da označi komentar za sviđanje. Nadalje je sve isto kao u scenariju *Prijavljeni korisnik ooznačava za sviđanje komentar*

## Posebni zahtevi

Ne postoje posebni zahtevi.

## Preduslovi

Da bi korisnik mogao označiti da mu se komentar sviđa potrebno je da bude prijavljen. Gost objavi može pristupati direktnom vezom do objave, koja može da mu bude poslata od strane nekog prijavljenog korisnika.

## Posledice

Posledice označavanja komentara za sviđanje su ažuriranje baze podataka
i prikaza novog statusa sviđanja za taj komentar.
