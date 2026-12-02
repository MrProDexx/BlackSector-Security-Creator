# BlackSector Security Creator

**Version:** 1.1.0

A BlackSector Security Creator biztonsági csoportok, vészkapcsolók, forgó vészlámpák és állítható magasságú biztonsági redőnyök elhelyezésére és vezérlésére szolgál. A beállítások és az eszközök adatbázisban tárolódnak.

## Követelmények

- FiveM (GTA V Legacy), OneSync.
- ESX Legacy (`es_extended`) vagy QBCore (`qb-core`).
- `oxmysql`, `ox_target` és működő MySQL/MariaDB adatbázis.
- A csomaghoz tartozó `blacksector_security_assets` resource.

## Telepítés

1. Másold a `blacksector_security` és a `blacksector_security_assets` mappát a szerver `resources` könyvtárába.
2. Új telepítésnél futtasd az `install.sql` fájlt a szerver adatbázisán.
3. A `config/config.lua` fájlban válaszd ki a frameworköt, az értesítőrendszert és a szerkesztési jogosultságokat.
4. A `server.cfg` fájlban a kiválasztott framework, az oxmysql és az ox_target után indítsd a két resource-ot. ESX esetén például:

```cfg
ensure oxmysql
ensure es_extended
ensure ox_target
ensure blacksector_security_assets
ensure blacksector_security
```

QBCore esetén az `es_extended` helyett `qb-core` szükséges, a configban pedig `Config.Framework = 'qbcore'` és `Config.Notify = 'qbcore'` (vagy `custom`).

5. A megfelelő jogosultsággal a `/securitycreator` paranccsal nyitható meg a kezelőfelület.

Már működő 1.0.9-es telepítés esetén nem szükséges újra importálni az SQL-t. A meglévő adatbázis és a lerakott eszközök megmaradnak. Régebbi, eltérő sémájú adatbázisról történő átállás előtt készíts mentést, és ellenőrizd a sémát; az install.sql új telepítésre készült, nem végez automatikus migrációt.

## Használat

- Hozz létre biztonsági csoportot, majd helyezd el a kapcsolókat, lámpákat és redőnyöket.
- Nyilak: mozgatás; Page Up / Page Down: magasság; egérgörgő: forgatás; Shift + görgő: finom forgatás; E: mentés; Backspace: megszakítás.
- A redőny útja 0,50–4,00 méter között, eszközönként állítható; a kívánt értéket a padlószinthez kézzel kell igazítani.
- Az OX Target segítségével a vészjelzés bekapcsolható, kikapcsolható, aktív állapotban a hang külön némítható.
- Csoportonként opcionális kikapcsolási PIN-kód állítható be.
- A kapcsoló LED-textúracseréje kliensenként globális; a külön csoportok riasztási állapota és redőnyvezérlése ettől független.

## Testreszabás

- `config/config.lua`: framework, szerkesztési jogosultságok, távolságok, sebességek, hangerő.
- `notify/notify.lua`: egyedi értesítő; a configban állítsd a `Config.Notify` értékét `custom`-ra, majd szerkeszd a meglévő eseménykezelőt.
- `html/`: felület, előnézeti képek és az `alarm.ogg` riasztási hang.
- `blacksector_security_assets/stream/*.ytd`: textúrák. Tartsd meg a fájl- és textúraneveket.

A script újraindításakor csak a `restart blacksector_security` parancsot használd. Az assets resource maradjon futva, így a modellek és textúrák nem kerülnek újratöltésre a script restartja miatt.

## Cfx Asset Escrow

A két resource külön-külön feltölthető a Cfx Portalra. A manifest a kliens- és szerverkódot, valamint a YDR modelleket nem zárja ki az Escrow-védelemből. A config, az értesítő, a NUI és a YTD fájlok szerkeszthetők maradnak. A tényleges titkosítás a Cfx Portalon történik, nem a forráscsomagban.

A YTYP formátum a hivatalos Cfx Asset Escrow támogatott formátumai között nem szerepel; a manifest nem veszi fel a kivételek közé, de a titkosítása nem garantálható. A két resource nevét és függőségi sorrendjét ne módosítsd.

Dokumentáció: https://docs.fivem.net/docs/server-manual/asset-escrow/
