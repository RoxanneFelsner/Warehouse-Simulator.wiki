# Funkcionális specifikáció

#### Főmenü:
- Új szimuláció indítása
- Új elemzés indítása
- Kilépés

#### Általános
- Raktár megjelenítése
- Kamera mozgatás és nagyítás
- Robotok:
	- Robotok megjelenítése
	- A robotok állapotát a pozíciójuk és az irányultságuk határozza meg
	- A robotok diszkrét időpontonként lépnek 
	- A robot 1 lépésben:
		- 90 fokot fordul valamilyen irányba, 
		- az előtte lévő cellába lép, amennyiben az üres
		- nem csinál semmit
	- A raktári állványok akadályok, ahova nem tudnak a robotok lépni és a raktárát sem hagyhatják el
- Célok:
	- Célok megjelenítése
	- A teljesített cél eltűnik
- UI:
	- Folyamatjelző sáv mutatja a szimuláció/visszajátszás állapotát
	- Általános statisztikák megjelenítése
	- Robotot kiválasztva kamera követi azt, és statisztika panelben megjelenik a robot állapota
	- Célt kiválasztva statisztika panel

#### Szimuláció futtatása előtt:
- Beállítások módosítása (konfigurációs fájl, maximális lépésszám, 1 lépés ideje, előfeldolgozás ideje, naplófájl helye)

#### Szimuláció futtatása:
- Szimuláció megszakítása és kilépés
- Robotok mozgása:
	- Mozgásukat a Központi Kezelőegység irányítja 
- Célok:
	- Új cél kiosztása a következő üres robotnak
- Naplózás:
	- Szimuláció végén a releváns adatok mentése a felhasználó által megadott fájlba

#### Elemzés indítása előtt:
- Konfigurációs fájl, illetve naplófájl megadása

#### Elemzés:
- Elemzés megszakítása és kilépés
- Robotok mozgása:
	- Pozíció és irány a visszajátszásnak megfelelően
- Célok:
	- Célok megjelenése a naplófájlnak megfelelően
- UI:
	- Visszajátszás szüneteltetése/folytatása/tekerése
	- Visszajátszás sebességének módosítása