Puslapių pakeitimai stebimi keliais būdais:

## Individualių puslapių pakeitimai

### Sąrašas

Sektinus puslapius galima įrašyti atskirame puslapyje, sąraše.

- Sukuriame puslapį pvz.: [Profiles.Tautrimas-seka](Profiles/Tautrimas-seka). (Įveskite naršyklės laukelyje reikiamą puslapio vardą ir gausite pasiūlymą kurti puslapį).
- Įrašę naršyklėje `http://lekp.info/Profiles/Tautrimas-seka`**`?action=atom`**, pamatysime, jog rodoma sąraše išvardintų puslapių atnaujinimai srauto pavidalu, kurį galima prenumeruoti.

Norėdami turėti tokį sąrašą, susikurkite puslapį su `-seka` galūne [Profiles](Profiles/Profiles) grupėje ir įrašykite sektinus puslapius. Prenumeruokite ir\... viskas! Daugiau informacijos: [WebFeeds](http://www.pmwiki.org/wiki/PmWiki/WebFeeds).

### Vieno puslapio prenumerata

Kiekvienas puslapis turi savo **[istoriją](Prenumeravimas?action=diff)**. Norint ją prenumeruoti, reikia pridėti `?action=pagefeed` prie puslapio vardo adreso laukelyje (tarkim `http://lekp.info/Prenumeravimas`**`?action=pagefeed`**). [PageFeed](http://www.pmwiki.org/wiki/Cookbook/PageFeed) dokumentacija.

## Visi pakeitimai

- Visų puslapių pakeitimai matomi puslapyje **[Site.AllRecentChanges](Site/AllRecentChanges)**.
- Tam tikros [grupės](Grupė) pakeitimai matomi tos grupės puslapyje **RecentChanges**. Pvz.: **[Profiles.RecentChanges](Profiles/RecentChanges)** arba **[Main.RecentChanges](RecentChanges)**.

### Pakeitimų stebėjimas

Jei norite sekti šiuos pakeitimus nesilankydami be reikalo svetainėje, galite juos prenumeruoti srautu (RSS arba Atom). Reikės tik srauto skaityklės ([Google reader](http://www.google.com/reader) arba kt.).

1.  Nukeliaukite, tarkime, į [Site.AllRecentChanges](Site/AllRecentChanges).
2.  Jei adreso juostoje atsirado srauto ikonėlė, spauskite ją ir užsiprenumeruokite srautą.
3.  Jei ne,
    1.  Naršyklėje adreso gale prirašykite ?action=atom (arba =rss. Atom -- naujesnis formatas). Spauskite Įvesti (angl. Enter).
        Jei naudojate pakankamai atnaujintą naršyklę, išvysite pasiūlymą prenumeruoti šį srautą keliomis tarnybomis. Tarp jų bus ir minėtasis *Google Reader*.
    2.  Jei naršyklė nedavė jokio pasirinkimo, nukopijuokite visą srauto adresą (tarkim **http://lekp.info/Site/AllRecentChanges?action=atom** ir įveskite į savo srauto skaityklę kaip naują srautą (angl. *new feed* ar *create feed*).

Dabar, apsilankę srauto skaityklėje matysite puslapių pakeitimus vos tik jie atsiras.