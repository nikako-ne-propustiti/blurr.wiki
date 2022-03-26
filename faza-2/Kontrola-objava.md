# Uvod

## Rezime

Definisanje scenarija upotrebe funkcionalnosti kontrole objava.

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
| 1        | Šta ako korisnik postavi objavu a onda je obriše pre nego što je administrator prekontroliše? | 
| 2        |                             | 
| 3        |                             | 
| 4        |                             | 

# Scenario kontrole objava

## Kratak opis

Kako se na društvenim jako često dešava zloupotreba servisa zarad
postavljanja neželjenog ili ilegalnog sadržaja, potrebno je imati neki
način kontrole objava u aplikaciji. Ova funkcionalnost dostupna je samo
administratoru, i kroz nju administrator ima opciju da briše objave.

## Tok događaja

### Administrator prihvata objavu

1.  Administrator posećuje interfejs za kontrolu objava, sličan korisničkom interfejsu za pregled objava
2.  Administrator pregleda objavu i utvrđuje da je prihvatljiva
3.  Administrator pritiska dugme za izbacivanje objave iz reda za kontrolu
4.  Aplikacija sakriva objavu i označava je kao prekontrolisanu u bazi podataka
5.  Administrator nastavlja sa kontrolom ostalih objava

### Administrator briše objavu

Prvi korak je isti kao u prethodnom toku.

2.  Administrator pregleda objavu i utvrđuje da nije prihvatljiva
3.  Administrator pritiska dugme za brisanje objave
4.  Aplikacija briše objavu, pri čemu se briše njen tekstualni sadržaj, slika i eventualni heštegovi iz baze podataka, a zatim je sakriva iz interfejsa
5.  Administrator nastavlja sa kontrolom ostalih objava

### Korisnik posećuje interfejs za kontrolu

Ukoliko korisnik koji nije administrator poseti interfejs za kontrolu
objava preusmerava se na glavnu stranicu.

## Posebni zahtevi

Kako bi korisnici znali kakav tip sadržaja jeste ili nije dozvoljen na
sajtu, potrebno je u podnožju stranice postaviti vezu ka pravilima
upotrebe sajta.

## Preduslovi

Kako bi korisnik kontrolisao objave, mora biti administrator.

## Posledice

Posledice brisanja objave su da se objava, kao i slikovni sadržaj i
heštegovi brišu iz baze podataka. Posledice izbacivanja objave iz reda
za kontrolu su da se objava označava kao prekontrolisana u bazi
podataka.
