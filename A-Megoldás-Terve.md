## Programszerkezet
A programot modell/nézet architektúrában valósítjuk meg. A modell tartalmazza a feladat végrehajtását szolgáló programegységeket, az állapotkezelést, valamint az adatkezelést. A nézet tartalmazza a grafikus felhasználói felület megvalósítását, a felület elemeit és az eseménykezelőket.
A felhasználó a nézettel kommunikál, a modell és a nézet egymással. A nézet meghívja a modell publikus műveleteit. A modell úgy kommunikál a nézettel, hogy a nézet kiolvassa a modell egyes változóit.

## Modell
A modell lényegi részét a Model osztály valósítja meg, amely szabályozza a tábla tevékenységeit, valamint a játék egyéb paramétereit, úgymint a játékban résztvevő játékosok számát (**jatekosMennyiseg**), ami lehet 2-4.
A jelenleg irányított játékos bábut a **kinekALepese** változó határozza meg. A játékos táblán való léptetését a **mozgat** metódus, a mező által meghatározott változások végbemenetelét a **mezoHatasa**, a következő játékosra való váltást a **kovJatekos** metódus végzi. A játék végéről a **isJatekvege** tájékoztat. 

A játékosok adatait a **Jatekos** osztály kezeli. Tárolja a játékos nevét, kredit mennyiségét, és pozícióját.


## Nézet
A modell egy példányát a **Start** osztály tárolja (**model**). A felhasználó itt állítja be a játékban résztvevő játékosok számát és itt adja meg a játékosok neveit.

A játéktábla megjelenítéséért a **Tabla** osztály felelős A játékosok minden lehetséges pozíciójának ábrázolásához szükséges objektumot előállít és azoknak a láthatóságainak módosításával ábrázolja a modellben meghatározott állapotot, a **rajzolBabuk** metódus által. Hasonlóan végzi a mezők tulajdonosainak megjelenítését (**rajzolTulaj**).

**NeptunUzenetJelzes** felelős a Neptun mező által kiváltott, neptun üzenet jelzés felugró ablakot megjelenítéséért és egy a Neptun Üzenet részleteit megjelenítő Uzenet objektum létrehozásáért a gomb megnyomásakor. 

**Uzenet** a Neptun üzenet megjelenítéséért felelős osztály.

**JatekVege** a Játék Vége képernyő megjelenítéséért felelős osztály.

**Informacio** a játék szabályait bemutató felugó ablak megjelenítéséért felelős osztály.