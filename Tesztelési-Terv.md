# Tesztelés

A modell funkcionalitása _egységtesztek_ segítségével lett ellenőrizve a **ModelTest** osztályban. Mivel a véletlenszerű értékek generálásért felelős metódusok elkülöníthetőek a programkódban, az értékek alapvetően incializált értékeinek használatával tudunk determinisztikus teszteseteket alkalmazni.

Az alábbi tesztesetek kerültek megvalósításra:

### **testIsJatekVege**:
1. Egy játékos kredit összegének változtatásával leellenörizzük, hogy felismeri a program a gyözedelmi kritérium beteljesülését.

### **testKovJatekos**:
1. Teszteljük az alapvető funkcionalitást.
2. Teszteljük, hogy a beállított játékosok mennyiségének megfelelöen müködik.

### **testMezoVasarlas**:
1. Szimuláljuk egy konkrét mező megvásárlását, és ellenőrizzuk, hogy a játékos kredit összege az előírtaknak megfelelöen változik, valamint, hogy a program megfelelően tárolja, hogy ki az adott mező tulajdonosa.

### **testMezoHatasa**:
1. Szimuláljuk azt az esetet, amikor egy játékos egy konkrét büntető mezőre lép (Olyan mező ami közvetlen kreditváltozást eredményez). Leellenőrizzük, hogy a játékos kredit összege az előírtaknak megfelelően változott.
2. Szimuláljuk azt az esetet, amikor egy játékos egy Neptun Kártya mezőre lép. Leellenőrizzük, hogy a modell megfelelően kommunikálja, a Neptun Üzenetjelzéssel kapcsolatos grafikus megjelenítés szükségletét. Valamint, hogy a játékos kredit összege az előírtaknak megfelelően változott.
3. Szimuláljuk azt az esetet, amikor egy játékos megvásárol egy megvásárolható mezőt és egy másik játékos rálép erre a mezőre. Ellenőrizzük, hogy a két játékos kreditjei az előírtaknak megfelelően változtak.

### **testMove**:
1. Ellenőrizzük, hogy a játékos pozíciója a dobókocka eredményének megfelelően változik.
2. Ellenőrizzük, hogy a lépés utáni pozíció érvényes. Tehát a bábuk a táblán köröket tesznek meg.

