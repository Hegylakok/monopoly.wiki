# Tervezés:

## Programszerkezet:
A programot modell/nézet architektúrában valósítjuk meg. A modell tartalmazza a feladat végrehajtását szolgáló programegységeket, az állapotkezelést, valamint az adatkezelést. A nézet tartalmazza a grafikus felhasználói felület megvalósítását, a felület elemeit és az eseménykezelőket 
A felhasználó a nézettel kommunikál, a modell és a nézet egymással. A nézet meghívja a modell publikus műveleteit. A modell úgy kommunikál a nézettel, hogy a nézet kiolvassa a modell egyes változóit. 

## Modell:
A modell lényegi részét a Model osztály valósítja meg, amely szabályozza a tábla tevékenységeit, valamint a játék egyéb paramétereit, úgymint a játékban résztvevő játékosok számát (**jatekosMennyiseg**), ami lehet 2-4.
A jelenleg irányított játékos bábut a **kinekALepese** változó határozza meg. A játékos táblán való léptetését a **move** metódus, a mező által meghatározott változások végbemenetelét a **mezoHatasa**, a következő játékosra való váltást a **kovJatekos** metódus végzi. A játék végéről a **isJatekvege** tájékoztat. 

## Nézet:
A modell egy példányát a Start osztály tárolja (model).
A játéktábla megjelenítéséért a Tabla osztály felelős A játékosok miden lehetséges pozíciójának ábrázolásához szükséges objektumot előállít és azoknak a láthatóságainak módosításával ábrázolja a modellben meghatározott állapotot, a rajzolBabuk metódus által. Hasonlóan végzi a mezők tulajdonosainak megjelenítését (rajzolTulaj).  
