![](https://raw.githubusercontent.com/Hegylakok/monopoly/main/doc/logosmall.png)
# A Feladat Megfogalmazása
## A Projektről
El szeretnénk készíteni egy olyan Monopoly szerű társasjátékot, ami az ELTE Savaria Egyetemi Központhoz kapcsolódik.
* Nincs életkori korlát
* Fizetőeszköz -> kredit
* Cél -> bizonyos kreditmennyiség elérése
* Játékidő -> min. 10p
* Vásárolható mező -> min. 10db
* Felhasználóbarát felület
* Játéktér legyen kétdimenziós
* Mezők -> ELTE részei
* Meglepetés Kártyák -> Neptun-üzenetek
* Start -> bizonyos kreditmennyiséggel
* Körök eleje -> kreditet kapnak
* Bizonyos mezőkre lépve a játékos köteles fizetni

## Kinézet
Maga a játéktér legyen kétdimenziós, a mezők vonatkozzanak az Eötvös Loránd Tudományegyetem egyes részeire, vagy annak mindennapjaira.
A meglepetés kártyák Neptun-üzeneteket rejtenek, amik a játékosok előremenetelét befolyásolják, pl.:
* "Értesítés önköltséges formára történő átsorolásról  (random mennyiségű kreditet nyersz  vesztesz)"
* "Ügyintéző általi lejelentkeztetés történt egy tantárgyról (random mennyiségű kreditet nyersz  vesztesz)"
* "Kurzus órarendi adatai módosultak (véletlenszerű mennyiségű kreditet nyersz vagy éppen vesztesz)"
* "Kérés státusz módosítása történt, ezért (véletlenszerű mennyiségű kreditet nyersz vagy éppen vesztesz)"
* "Az 5vös 5km-es futóversenyen vettél részt, menj a Start mezőre, és vedd fel a megérdemelt krediteket!"
* "A B-Clubban csapattál hajnalig, kimaradsz egy körből."
* "Teams-ről ledobott a wifi, ezért elvesztettél 1 kreditet."

## Játékmenet
* A játékosok egy bizonyos mennyiségű kredittel kezdenek, és minden kör elején adott mennyiséget kapnak.
* A Neptun mezőre lépve a játékos meglepetés kártyát húz, amely alapján változik a kreditmennyisége, átlaga stb.
* Egyes játéktáblán elhelyezkedő mezők (tantermek, épületrészek) megvásárolhatóak, így ha azokra egy másik játékos lép, akkor köteles fizetni a tulajdonos részére a megvásárolt mezőhöz tartozó kreditmennyiséget. 
* Bizonyos mezőkre lépve a játékos köteles fizetni a mezőn található szolgáltatás(ok)ért. 

## Megvalósítási terv
* A csapat humán, hardveres és szoftveres erőforrásai a projekt megvalósításához rendelkezésre állnak.
* A megvalósítás várható költsége alacsony, a szoftver kis erőforrásigényű (lásd: processzor- és memória-kihasználás).
* A szoftver várhatóan nem igényel nagymértékű későbbi karbantartást, illetve folyamatos üzemeltetési költsége sincs.
* Bár a megrendelő nem tért ki minden részletre a megbízás során, illetve több részlet kivitelezését a csapatra bízta, a projekt megvalósítása közben a megrendelővel folyamatos kapcsolattartás szükséges.
