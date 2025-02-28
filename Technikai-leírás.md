Az Emmánuel Dalraktár technikai leírása
=================================

## Emmet.yaml
Az énekeket egy egyedi, Emmet.yaml nevű formátumban tároljuk, aminek a részleteit az [Emmet.yaml dokumentációjában](./Emmet.yaml) dokumentumban találod.

## Build infrastruktúra
Minden alkalommal, amikor egy SemVer-formátumú (pl. `1.2.3`) taget pusholnak a `main` branch-re, elindul egy GitHub Actions workflow, ami a következőket teszi:

- Lefuttat több konvertert (OpenSong, JSON, Diatár, stb).
- A JSON kimenetet átmásolja FTP-vel az Emmet tárhelyére.
- Készít egy új release-t, aminek a letöltései közé feltölti a konverziók eredményeit.

Az elkészült fájlok közül a laikusok számára is relevánsakat a [főoldalon](./Home.md) listázzuk. A többi fájl:

- [emmet.json](https://github.com/emmanuelkozosseg/edra/releases/latest/download/emmet.json) – az Emmet által használt JSON formátum; az összes ének YAML-je egyetlen JSON-ba összeolvasztva

## Konverter
A `/bin/convert.py` végzi az Emmet.yaml formátumú énekek konvertálását más formátumokba.

    ./convert.py [--debug] <konverter-neve> --from-dir <forrásmappa> [<konverter-paraméterei>]

Általános paraméterek (kötelező a konverter neve *előtt* szerepelniük):

- `--debug`: bizonyos konverterek több információt logolnak

A konvertereknél előforduló gyakori paraméterek (kötelező a konverter neve *után* szerepelniük):

- `--from-dir`: forrásmappa, ahol a konverter az Emmet.yaml formátumú énekeket találja (minden konverternél kötelező!)
- `--to-dir`: célmappa, ahova a konverter az elkészült fájlokat helyezi; ha nem létezik, megpróbálja létrehozni
- `--to-file`: célfájl, amibe a konverter a kimenetét írja; a tartalmazó mappának léteznie kell

### OpenSong
OpenSong formátumba konvertál, megőrizve a mappastruktúrát.

    ./convert.py opensong --from-dir <forrásmappa> --to-dir <célmappa>

### Emmet JSON
Az Emmet által használt JSON-ba konvertál.

    ./convert.py emmet-json --from-dir <forrásmappa> --to <célfájl>

### OpenLyrics
OpenLyrics formátumba konvertál.

Csak a *Jézus él!* (emm_hu) énekeskönyv énekeit használja.

    ./convert.py openlyrics --from-dir <forrásmappa> --to-dir <célmappa> [--openlp]

- `--openlp`: úgy készíti el a fájlokat, hogy OpenLP-ben könnyebb legyen az énekek használata (a címük elé illeszti a számukat, a refrént dőltté teszi)

### Diatár
Diatár DTX formátumba konvertál.

Csak a *Jézus él!* (emm_hu) énekeskönyv énekeit használja.

    ./convert.py diatar --from-dir <forrásmappa> --to <célfájl>

### EmmaSongs
A nemzetközi EmmaSongs mobilalkalmazás mögött álló adatbázis által használt formátumba konvertál.

A célmappában két almappát hoz létre:

- *docx*: Word dokumentumok (Christelnek ezeket kell elküldeni)
- *txt*: txt fájlok, ellenőrzéshez

A konverter csak a *Jézus él!* (emm_hu) énekeskönyv dalait használja, és figyelmen kívül hagyja

1. a 700-as (zsoltárok), E-s és I-s énekeket;
2. azokat, amelyeknél nincs megadva a sorszám a nemzetközi énekeskönyvben (emm_fr);
3. azokat, amelyeknek nem magyar (hu) a szövege.

```
./convert.py emmasongs --from-dir <forrásmappa> --to-dir <célmappa>
```

### PDF
PDF formátumba konvertál.

Csak a *Jézus él!* (emm_hu) énekeskönyv énekeit használja.

    ./convert.py pdf --from-dir <forrásmappa> --to <célfájl>