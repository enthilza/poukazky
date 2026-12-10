# Poukážky

Navrhnite si poukážku, načítajte zoznam z CSV a vytlačte celú sériu na A4. Prednú aj zadnú stranu môžete upraviť samostatne a výsledok uložiť do PDF.

**[Stiahnuť poukazky.exe pre Windows x64](https://github.com/enthilza/poukazky/releases/latest/download/poukazky.exe)** · [Poznámky k vydaniu](https://github.com/enthilza/poukazky/releases/latest)

Aplikácia funguje na Windows 10 od verzie 2004 a na Windows 11. Stačí uložiť jeden súbor do priečinka, do ktorého máte právo zapisovať, a spustiť ho. Obsahuje aj potrebné prostredie .NET.

## Prvá poukážka

Rozhranie má nepriehľadnú modro-žltú schému. Tlačidlom v záhlaví prepnete medzi tmavou modrou a svetlou bledomodrou so žltými prvkami.

1. Kliknite na **Ukážka** a prezrite si vzorovú sériu. Tlačidlom **Nová** začnete vlastný návrh.
2. V paneli **Poukážka** vyberte formát alebo zadajte vlastnú šírku a výšku v milimetroch. Tlačidlom medzi nimi prehodíte orientáciu.
3. Na kartách **Predná** a **Zadná** vyberte pozadie vo formáte PNG, JPG alebo BMP. Pri prázdnej zadnej strane bude tlač jednostranná.
4. Kliknite na **Načítať CSV**. V okne **Stĺpce z CSV** nastavte hlavičku, vyberte stĺpce a potvrďte **Použiť výber**. Vybrané polia presuňte zo zoznamu na požadované miesto. Jedno pole môžete použiť viackrát.
5. Tlačidlom **Polia** vpravo hore zobrazíte zoznam umiestnených polí na oboch stranách. Pomocou šípok skontrolujte jednotlivé záznamy. V režime **Náhľad A4** si prezrite celé hárky.
6. Zvoľte **Tlačiť** alebo **Export PDF**. Tlačidlom **Uložiť** si odložíte šablónu aj s obrázkami, výberom stĺpcov a typmi kódov. Pri ďalšom použití zachovajte názvy stĺpcov v CSV. Ak nemáte hlavičku, zachovajte poradie stĺpcov.

## CSV s hlavičkou

```csv
Číslo;Hodnota;Meno a priezvisko;CIAR KÓD;Platnosť
000001;25 €;Lucia Nováková;8584027341404;31. 12. 2027
000002;50 €;Peter Kováč;8584027341411;31. 12. 2027
```

Nechajte zapnuté **Prvý riadok obsahuje názvy stĺpcov**. V prvom riadku musia byť jedinečné názvy polí. Každý ďalší riadok vytvorí jednu poukážku. Použiť môžete bodkočiarku, čiarku alebo tabulátor a kódovanie UTF-8 alebo Windows-1250.

Pre **CIAR KÓD** sa automaticky predvolí EAN-13 bez ohľadu na veľkosť písmen. Túto voľbu môžete zmeniť alebo vypnúť. Kód môže obsahovať ktorýkoľvek stĺpec.

## CSV bez hlavičky

Skopírujte oba riadky do textového súboru, uložte ho v UTF-8 ako `skuska.csv` a otvorte cez **Načítať CSV**.

```csv
000123;8584027341404;Žltá poukážka;Jana;interné
000124;8584027341411;Druhý kus;Peter;iné
```

Vypnite **Prvý riadok obsahuje názvy stĺpcov**. V náhľade sa zobrazia dva záznamy. Vyskúšajte tieto nastavenia.

| Stĺpec | Použiť | Čiarový kód | Typ kódu |
|---|---|---|---|
| 1 | Áno | Áno | Code 128 |
| 2 | Áno | Áno | EAN-13 |
| 3 | Áno | Áno | QR Code |
| 4 | Áno | Nie | Text s menom |
| 5 | Nie | Nie | Vynechaný |

Kliknite na **Použiť výber**. Štyri polia môžete potiahnuť na líce alebo rub. Cez **Vybrať stĺpce** upravíte nastavenia aj po importe. Typ kódu platí pre všetky výskyty daného stĺpca na oboch stranách.

Na výber sú EAN-13, EAN-8, Code 128, Code 39, Interleaved 2 of 5 a QR Code. Pri EAN zadajte aj kontrolnú číslicu. Chybné hodnoty zastavia tlač aj export. Hlásenie uvedie riadok, stĺpec a typ kódu.

## Odstránenie poľa

Kliknite na umiestnený text alebo kód a stlačte **Delete**. Odstráni sa len označený výskyt. Rovnaký stĺpec môžete vložiť viackrát na prednú aj zadnú stranu. Pri úprave hodnôt v nastaveniach kláves Delete upravuje vstup.

## Tlač na A4

- V ponuke sú platobná karta, pôvodná poukážka, dve vizitky, A7, A6, A5, DL, fotografia 10 × 15 cm a štvorec 10 × 10 cm.
- Počet kusov na hárku závisí od rozmerov, okrajov, medzier a rezových značiek. Aplikácia môže poukážky otočiť o 90° na lepšie využitie papiera.
- Pred väčšou sériou vyskúšajte jeden hárok. Pri obojstrannej tlači zvoľte správnu hranu otáčania. Menšiu odchýlku zadnej strany vyrovnáte posunom X a Y.
- Pri tlači z PDF použite skutočnú veľkosť (100 %).

## Ako zarovnať obe strany

Tlačidlo **Kompenzácia** v hornej lište je dostupné aj pri označenom poli. Posúva celú zadnú stranu od jej horného ľavého rohu. Pozerajte sa na papier zadnou stranou k sebe.

| Nastavenie | Kladná hodnota (+) | Záporná hodnota (−) |
|---|---|---|
| X · vodorovne | Doprava | Doľava |
| Y · zvislo | Nadol | Hore |

Zadajte milimetre, napríklad `−1,5` a `+0,8`, alebo použite tlačidlá po **0,1 mm**. **Vynulovať** nastaví oba posuny na nulu. **Použiť** potvrdí zmenu, **Zrušiť** zachová pôvodné nastavenie. Kompenzácia sa prejaví v náhľade A4, PDF aj tlači a uloží sa spolu so šablónou.

Ak je rub oproti lícu o 1 mm vpravo a o 1 mm nižšie, znížte obe aktuálne hodnoty o 1 mm. Pri pôvodných nulách teda zadajte X = −1 a Y = −1. Predná strana sa neposunie.

Na presné meranie použite kalibračný hárok.

1. Kliknite mimo polí poukážky. Vpravo v časti **Obojstranná tlač** nastavte hranu otáčania a pri prvej skúške oba posuny na nulu.
2. V časti **Kalibračný hárok** (pri nízkom okne **Kalibrácia**) vyberte **Tlačiť** alebo **PDF**. Stačí jeden list A4 vytlačený obojstranne pri mierke 100 %. Na líci skontrolujte pravítkom úsečku s dĺžkou 100 mm.
3. Držte hárok rubom k sebe proti svetlu. Od stredu krúžku odčítajte polohu presvitajúceho kríža. Každý dielik je 1 mm. Vľavo a hore sú záporné hodnoty.
4. Odchýlku pripočítajte k hodnotám **Posun X** a **Posun Y**. Ak je krúžok 1 mm vpravo a 1 mm nižšie ako kríž, znížte obe hodnoty o 1 mm. Zadať môžete aj desatiny milimetra. Skúšku zopakujte a šablónu uložte.

Posun mení iba rub. Ak sa odchýlky v jednotlivých rohoch výrazne líšia, skontrolujte mierku a vedenie papiera v tlačiarni. Jedným posunom sa nedá odstrániť pootočenie ani zmena mierky.

## Pozadie polí

Kliknutím na text, čiarový kód alebo QR kód zobrazíte voľbu **Priehľadné pozadie**. Nové polia sú priehľadné. V starších šablónach sa zachová biela plocha pod kódmi. Na tmavom alebo vzorovanom obrázku priehľadnosť kódu vypnite, aby aj okolo neho zostalo čisté biele miesto. Pred tlačou série vyskúšajte načítanie vytlačeného kódu.

## Aktualizácie a súkromie

Údaje z CSV a obrázky sa spracúvajú lokálne. Šablóna obsahuje pozadia, názvy použitých polí a nastavenia návrhu. Riadky CSV zostávajú v samostatnom súbore.

Aplikácia kontroluje nové vydania na GitHube. Aktualizáciu nainštaluje po vašom potvrdení. Pred výmenou súboru overí podpis manifestu RSA-3072, SHA-256, veľkosť, verziu a spustenie novej aplikácie. Windows môže pri prvom spustení zobraziť upozornenie SmartScreen, keďže EXE nemá podpis Authenticode.

Ak Windows dočasne zamkne súbor, aktualizátor od verzie 1.0.2 opakuje výmenu až 10 sekúnd. Prechod zo staršej verzie ešte zabezpečuje pôvodný aktualizátor. Ak zlyhá, zatvorte všetky spustené kópie aplikácie a nahraďte pôvodný súbor [najnovším poukazky.exe](https://github.com/enthilza/poukazky/releases/latest/download/poukazky.exe).

Tento repozitár slúži na distribúciu aplikácie a jej aktualizácií.
