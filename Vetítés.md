Hogyan vetítsek?
================

A vetítést az Emmánuel Közösség eseményein az **OpenSonggal** szoktuk megoldani.

## Hogyan telepítsem?

A legegyszerűbb, ha letöltöd az [OpenSong kezdőcsomagot](https://github.com/emmanuelkozosseg/edra/releases/latest/download/opensong-csomag.zip), ami tartalmazza:

- magát az OpenSong programot, hordozható formában (tehát nem kell telepíteni);
- minden Emmánueles beállítást (az Emmánueles ikont, a betűk formázását, stb.);
- és az összes ének legfrissebb változatát.

Miután letöltötted és kicsomagoltad, indítsd el az `OpenSong.exe` fájlt. A kibontott csomagot bárhova elmentheted.

## Hogyan frissítsem az énekeket?

1. Töltsd le az [OpenSong énekcsomagot](https://github.com/emmanuelkozosseg/edra/releases/latest/download/opensong-enekek.zip) (ami csak a dalszövegeket tartalmazza) és csomagold ki.
2. Keresd meg az OpenSong kezdőcsomagodon belül a `OpenSong Data\Songs` mappát (innen veszi fel az OpenSong az énekeket).
3. Az ott levő `Emmánuel` mappát töröld ki, és másold oda azt, amit frissen letöltött énekcsomagban találsz.

## Hogyan használjam?

Az összes vetítőprogram arra van felkészítve, hogy az esemény előtt összeállítasz egy énekrendet, amit aztán (esetleg kicsi változtatásokkal) levetítesz az esemény közben. Az Emmánueles dicsőítéseken azonban ez nem így működik, általában közvetlenül a következő ének előtt derül ki, hogy melyik lesz az, ezért egy kicsit kreatívan kell használni az OpenSongot is.

### Előkészületek (dicsőítés előtt)

1. Állítsd be az asztalod háttérképét sima feketére. (Windows 10-ben: jobb gomb az asztalon, _Személyre szabás_, és a középső, _Háttér_ legördülő menüben válaszd ki az _Egyszínű_ lehetőséget, a színek között pedig válaszd ki a feketét, ha nem eleve az van kiválasztva.)
2. Kösd össze a projektort a géppel, és a _Windows+P_ billentyűkombinációval ellenőrizd, hogy a kép _Kiterjesztés_ módban legyen.
3. Nyisd ki az OpenSongot, és menj át _Összeállítás módba_, ha még nem vagy ott.

    ![Módok](https://github.com/user-attachments/assets/952092d2-3407-483d-8a7a-5b7ce36b6241)

4. Baloldalt felül az _Összeállítások_ listájából válaszd ki az _Emmánuel.xml_ összeállítást.
    
    ![Összeállítások listája](https://github.com/user-attachments/assets/a1892c25-67b9-46e4-88a7-7c1355fc884e)

5. Mivel nem tudunk semmit az énekekről, kattints a legfelső, _Aktuális összeállítás_ dobozban a _Vetítés_, majd a _Két képernyő_ gombokra.

    ![Vetítés](https://github.com/user-attachments/assets/a753c9b1-d72f-4615-92c5-335809b2eb94)

    * Ha csak az _Egy képernyő_ és a _Két képernyő előnézettel_ opciók elérhetők, akkor ellenőrizd, hogy tényleg _Kiterjesztés_ módban van-e a kép.

### Működtetés (dicsőítés közben)

![OpenSong Vetítési Segédablak](https://github.com/user-attachments/assets/de4fa98e-a97c-4827-bb7a-3136ff5ffb0f)

Amikor elindítod a vetítést, az OpenSong főablaka eltűnik, és a vetítési segédablak jelenik meg.

* Középen fent látod az énekek listáját. Egyelőre teljesen üres.
* Baloldalt alul látod az aktuális dia előnézetét. Egyelőre ez is üres, mert nincs mit vetíteni. Ha elrejted a képernyőt, itt akkor is látod a szöveget, csak áthúzva.
* Jobboldalt látod a lehetőségeidet. Ezekre nem kell rákattintani, egy-egy billentyűvel is kiválaszthatók (szögletes zárójelben).

A képernyőt a **K** billentyűvel sötétíted el (fekete mód), az Emmánueles logót pedig az **L**-lel teszed ki (logó mód), és az **N**-nel térsz vissza normál módba, ahol látszanak a dalszövegek. Az N-et nem feltétlenül kell használnod: ha pl. logó módban megnyomod még egyszer az L gombot (ami a logó módot aktiválná), akkor visszatérsz normál módba.

> **Tipp:** szentségimádáskor, illetve olyan alkalmakkor, amikor nincs sok fény, érdemes a fekete háttérre váltani az énekek között, hogy a logó ne világítson. Egyébként tetszés szerint mindkettő használható.

Éneket a **Q** gombbal tudsz hozzáadni. 

1. Ha megnyomod, előjön a _Dal keresése_ ablak, és a kurzor a _Gyorskeresés_ mezőben villog.

    ![Dal keresése](https://github.com/user-attachments/assets/e479a336-2f7e-4f49-aeff-026246dfee6e)

2. Felül, a _Mappa kiválasztása_ legördülő menüben ki tudod választani az énekeskönyvet, ha nem stimmel.
3. A _Gyorskeresés_ mezőbe írd be az ének sorszámát 3 számjegyre kiegészítve, pl. `003`. ("Betűs" énekeknél a betű utáni számot 2 jegyre kell kiegészíteni, pl. `E05`.)
    * Tartsd észben, hogy a gyorskeresés az énekcímek **elejét** nézi a lenti listában. Például hiába tudod, hogy az _Örülj az Úrban, áldd az Ő nevét_ kezdetű éneket keresed, ha így keresel rá, nem fogja megtalálni, mert az ének címe: `024 Örülj az Úrban, áldd az Ő nevét.xml`. Ha teljes keresésre van szükséged, nyomd meg a Ctrl+F-et, de ez általában elég lassú.
    * Az imádságok is be vannak számozva, **I** betűvel kezdődnek.
4. Ha megvan az ének, kattints a _Hozzáad_ gombra (vagy üss Entert, de a numerikus billentyűzet Entere nem működik).

Ezután válts át normál módba, és szintén billentyűkkel tudsz váltani a versszakok között.

![Vetítés](https://github.com/user-attachments/assets/a0af789b-1597-4886-b443-06f7d1f3c0b7)

* A **fel/le nyilak** értelemszerűen az előző/következő versszakra ugranak.
* A **balra/jobbra nyilak** az előző/következő énekközbe ugranak. (Két ének közé az OpenSong mindig automatikusan berak egy üres diát.)
* Az **1, 2, 3, ...** gombokkal tudsz a megfelelő számú versszakra ugrani (V1, V2, V3, ...).
    * Néha egy versszak több darabra van szétszedve; ilyenkor **nyomd meg újra** a versszak számát, vagy használd a **fel/le nyilakat**.
* A **C** gomb a refrénre ugrik vissza (C = Chorus), a **B** pedig az átkötésre (B = Bridge).
* (Van még a **T**, ami a codára, és a **P**, ami az előrefrénre ugrik, de ezeket nem használjuk a dalszövegekben.)
* Az **Esc** gombbal lépsz ki az egész vetítésből.

### Tippek

* Érdemes először nyugodt körülmények között, _Két képernyő előnézettel_ vetítési módban játszani a programmal, amíg kitapasztalod, hogy hogyan működik.
* Amikor egy ének véget ér, az **L** billentyűvel ki szoktuk tenni a logót vagy a **K**-val a fekete képernyőt, és rögtön elő is szoktuk hozni a _Dal keresése_ ablakot a **Q** gombbal, hogy amint kiderül a következő ének, gyorsan be lehessen tölteni.

> **Figyelem:** Vetítési módban nem lehet törölni éneket. Ha rossz éneket ütöttél be, simán csak hagyd ott.