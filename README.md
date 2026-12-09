# Poukážky

Navrhnite si poukážku, načítajte zoznam z CSV a vytlačte celú sériu na A4. Prednú aj zadnú stranu môžete upraviť samostatne a výsledok uložiť do PDF.

**[Stiahnuť poukazky.exe pre Windows x64](https://github.com/enthilza/poukazky/releases/latest/download/poukazky.exe)** · [Poznámky k vydaniu](https://github.com/enthilza/poukazky/releases/latest)

Aplikácia funguje na Windows 10 od verzie 2004 a na Windows 11. Stačí uložiť jeden súbor do priečinka, do ktorého máte právo zapisovať, a spustiť ho. Obsahuje aj potrebné prostredie .NET.

## Prvá poukážka

1. Kliknite na **Ukážka** a prezrite si vzorovú sériu. Tlačidlom **Nová** začnete vlastný návrh.
2. V paneli **Poukážka** vyberte formát alebo zadajte vlastnú šírku a výšku v milimetroch. Tlačidlom medzi nimi prehodíte orientáciu.
3. Na kartách **Predná** a **Zadná** vyberte pozadie vo formáte PNG, JPG alebo BMP. Pri prázdnej zadnej strane bude tlač jednostranná.
4. Kliknite na **Načítať CSV**. Presuňte polia zo zoznamu na požadované miesto. Jedno pole môžete použiť viackrát.
5. Pomocou šípok skontrolujte jednotlivé záznamy. V režime **Náhľad A4** si prezrite celé hárky.
6. Zvoľte **Tlačiť** alebo **Export PDF**. Tlačidlom **Uložiť** si odložíte šablónu aj s obrázkami. Pri ďalšom použití načítajte nové CSV s rovnakými názvami polí.

## Príklad CSV

```csv
Číslo;Hodnota;Meno a priezvisko;CIAR KÓD;Platnosť
000001;25 €;Lucia Nováková;8584027341404;31. 12. 2027
000002;50 €;Peter Kováč;8584027341411;31. 12. 2027
```

Prvý riadok obsahuje jedinečné názvy polí. Každý ďalší riadok vytvorí jednu poukážku. Použiť môžete bodkočiarku, čiarku alebo tabulátor a kódovanie UTF-8 alebo Windows-1250.

Stĺpec **CIAR KÓD** je voliteľný. Na veľkosti písmen nezáleží. K dispozícii sú EAN-13, EAN-8, Code 128, Code 39, Interleaved 2 of 5 a QR Code. Pri EAN zadajte aj kontrolnú číslicu. Chybné hodnoty zastavia tlač aj export. Hlásenie ukáže čísla prvých chybných riadkov.

## Tlač na A4

- V ponuke sú platobná karta, pôvodná poukážka, dve vizitky, A7, A6, A5, DL, fotografia 10 × 15 cm a štvorec 10 × 10 cm.
- Počet kusov na hárku závisí od rozmerov, okrajov, medzier a rezových značiek. Aplikácia môže poukážky otočiť o 90° na lepšie využitie papiera.
- Pred väčšou sériou vyskúšajte jeden hárok. Pri obojstrannej tlači zvoľte správnu hranu otáčania. Menšiu odchýlku zadnej strany vyrovnáte posunom X a Y.
- Pri tlači z PDF použite skutočnú veľkosť (100 %).

## Aktualizácie a súkromie

Údaje z CSV a obrázky sa spracúvajú lokálne. Šablóna obsahuje pozadia, názvy použitých polí a nastavenia návrhu. Riadky CSV zostávajú v samostatnom súbore.

Aplikácia kontroluje nové vydania na GitHube. Aktualizáciu nainštaluje po vašom potvrdení. Pred výmenou súboru overí podpis manifestu RSA-3072, SHA-256, veľkosť, verziu a spustenie novej aplikácie. Windows môže pri prvom spustení zobraziť upozornenie SmartScreen, keďže EXE nemá podpis Authenticode.

Tento repozitár slúži na distribúciu aplikácie a jej aktualizácií.
