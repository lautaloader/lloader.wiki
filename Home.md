# Wiki

## [Ohjelman käyttöapu](https://github.com/lautaloader/lloader/wiki/K%C3%A4ytt%C3%B6-apu-apustus)

## Latauslinkit:

### [ZIP jossa vain yksi ajettava tiedosto](https://github.com/lautaloader/lloader/raw/master/Downloads/One_executable/lautaloader103_onefile.zip)

### [ZIP jossa eritellyt tiedostot ja kansiot](https://github.com/lautaloader/lloader/raw/master/Downloads/One_directory/lautaloader103_onedir.zip)



[Python .py file](https://github.com/lautaloader/lloader/blob/master/lautaloader103.py)

## Mitä eroa näillä on?
Pelkän .py-tiedoston ajamiseen tarvitset Python-tulkin.

Kaikissa ZIP-tiedostoissa on sisällytettynä tulkki ja tarvittavat lähdetiedostot valmiina käyttöön.

ZIP joka sisältää **pelkän ajettavan exe-tiedoston** avaa ohjelman hieman hitaammin, mutta on "kätevämpi".

ZIP joka sisältää **tiedostot ja kansiot eriteltyinä** avaa ohjelman hieman nopeammin.

_Vinkki: Vaihtoehtoisesti voit asettaa vaikka työpöydällesi pikakuvakkeen tästä kansiosta löytyvään exe-tiedostoon,
jolloin saat nopeasti avautuvan tiedoston, eikä sinun tarvitse vaivautua avaamaan kansioita._

Kaikki versiot ohjelmasta toimivat muutoin identtisesti.

***

Python-koodi on muutettu tiedostosta "lautaloader.py" ajettavaksi "pyinstaller"-ohjelmalla ja asetuksilla:
"pyinstaller --onedir --windowed --icon burgers_icon.ico lautaloader.py" sekä
"pyinstaller --onefile --windowed --icon burgers_icon.ico lautaloader.py"

ikoni saatavilla erikseen

Toimii ainakin Windows 7 ja 10.