# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti brisanja objave.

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

# Scenario brisanja objave

## Kratak opis

U zavisnosti od uloge koju ima, korisnik može obrisati objavu. Korisnik
može obrisati objavu isključivo ako ju je on i napravio. U suprotnom, on
nema tu opciju. Brisanje objave je takođe moguće od strane
administratora preko stranice za kontrolu objava, čiji je scenario
specifikovan u relevantnom dokumentu.

## Tok događaja

### Korisnik briše svoju objavu

1.  Korisnik pritiska dugme za brisanje (dugme u obliku kante za otpatke) pored dugmeta za otključavanje objave.
2.  Objava se briše.

## Posebni zahtevi

Nema posebnih zahteva.

## Preduslovi

Da bi korisnik dobio mogućnost da obriše objavu, on prvo mora biti
prijavljen. Mogućnost brisanja objave dostupna mu je isključivo ukoliko
je on napravio objavu.

## Posledice

Posledica brisanja objave je njeno uklanjanje iz baze.
