# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti odgovaranja na komentar.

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
| 1        |Šta se dešava ukoliko korisnik odgovara na komentar koji originalni postavljač u tom trenutku briše, ili se cela objava briše?| Računa se na to da neki deo sistema (baza podataka ili veb server) vodi računa o tome.
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario odgovaranja na komentar

## Kratak opis

U zavisnosti od uloge koje ima, korisnik može odgovarati na komentar.
Ukoliko korisnik nije prijavljen (tj. gost je) ne može odgovarati na
komentar i preusmeren je na formu za prijavljivanje pri pokušaju
odgovaranja na komentar. Prijavljeni korisnik, bez obzira na to da li je
otključao sliku ili ne, može odgovoriti i na necenzurisani i na
cenzurisani komentar.

## Tok događaja

### Prijavljeni korisnik odgovara na komentar

1.  Korisnik pritiska *Reply* na komentaru koji želi da komentariše
2.  Fokus se prebacuje na odeljak za pisanje komentara gde je najpre dodat tag korisnika kome se odgovara a kursor se nalazi nakon njega
3.  Korisnik, nakon unetog komentara, pritiska dugme *Post* nakon čega se komentar dodaje zajedno sa ostalim komentarima, ali sa tagom korisnika kome se odgovara ispred

### Neprijavljeni korisnik odgovara na komentar

Prvi korak je isti kao u prethodnom scenariju.

2.  Neprijavljeni korisnik je preusmeren na formu za prijavljivanje
3.  Nakon prijave, korisnik se automatski vraća na objavu na kojoj je želeo da odgovori na komentar. Nadalje je sve isto kao u scenariju *Prijavljeni korisnik odgovara na komentar*

## Posebni zahtevi

Ne postoje posebni zahtevi.

## Preduslovi

Da bi korisnik mogao odgovarati na objavu ili komentar, potrebno je da bude prijavljen. Gost objavi može pristupati direktnom vezom do objave, koja može da mu bude poslata od strane nekog prijavljenog korisnika.

## Posledice

Posledice odgovaranja na komentar su ubacivanje komentara u bazu
podataka i prikaz komentara u pregledu objave u realnom vremenu.
