# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti praćenja korisnika.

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
| 1        |Kako obavestiti korisnika o novim objavama sa naloga koji prate?| 
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario praćenja korisnika

## Kratak opis

Korisnik može da "prati" druge korisnike, odnosno da se na njegovom
personalizovanom pregledu objava pojavljuju objave korisnika koje on
prati. Opcija zapraćivanja, odnosno otpraćivanja korisnika dostupna je
na stranici korisnika, kao i na pregledu njegovih objava.

## Tok događaja

### Prijavljeni korisnik počinje da prati drugog korisnika sa objave drugog korisnika

1.  Prijavljeni korisnik (pratilac) pristupa objavi koja pripada nekom korisniku (praćenom)
2.  Pratilac aktivira dugme 'Follow' (zaprati), pored imena naloga praćenog
3.  Promena se propagira i dugme postaje dugme 'Unfollow' (otprati), i pratilac će dobijati objave praćenog u pregledu objava, što je detaljnije opisano u specifikaciji scenarija upotrebe *Izlistavanje objava*

### Prijavljeni korisnik prestaje da prati drugog korisnika sa objave drugog korisnika

1.  Prijavljeni korisnik (pratilac) pristupa objavi koja pripada nekom korisniku (praćenom)
2.  Pratilac aktivira dugme 'Unfollow' (otprati), pored imena naloga praćenog
3.  Promena se propagira i dugme postaje dugme 'Follow' (zaprati), i pratilac neće više dobijati objave praćenog u pregledu objava, što je detaljnije opisano u specifikaciji scenarija upotrebe *Izlistavanje objava*

### Prijavljeni korisnik počinje da prati drugog korisnika sa stranice njegovog profila

1.  Prijavljeni korisnik (pratilac) pristupa stranici profila koja pripada nekom korisniku (praćenom)

Ostatak scenarija nastavlja se identično kao u toku događaja
*Prijavljeni korisnik počinje da prati drugog korisnika sa objave drugog
korisnika.*

### Prijavljeni korisnik prestaje da prati drugog korisnika sa stranice njegovog profila

2.  Prijavljeni korisnik (pratilac) pristupa stranici profila koja pripada nekom korisniku (praćenom)

Ostatak scenarija nastavlja se identično kao u toku događaja
*Prijavljeni korisnik prestaje da prati drugog korisnika sa objave
drugog korisnika*.

## Posebni zahtevi

Nema.

## Preduslovi

Korisnik mora biti prijavljen na svoj nalog da bi pratio druge korisnike
i bivao praćen od strane drugih korisnika. Korisnici bez naloga (gosti)
ne mogu da prate druge korisnike.

## Posledice

Svaka promena statusa praćenja se beleži u bazi podataka. Objave
korisnika koje korisnik prati će biti prikazivane na prilagođenom
pregledu objava nekog korisnika, što je detaljnije opisano u
specifikaciji scenarija upotrebe *Izlistavanje objava*.
