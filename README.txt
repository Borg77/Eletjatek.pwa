ÉLETJÁTÉK – telepíthető PWA alkalmazás

MI VAN A CSOMAGBAN?
- index.html: maga az alkalmazás
- manifest.webmanifest: név, ikon, telepítési beállítások
- sw.js: offline gyorsítótár
- icons/: alkalmazásikonok

FONTOS: A csomag egy telepíthető webalkalmazás (PWA) forrása. Androidra a böngészőből telepíthető, de ehhez HTTPS-en elérhető webcímre kell feltölteni. A sima fájlmegnyitás nem elég a telepítéshez.

TELEPÍTÉS ANDROIDON
1. Töltsd fel a teljes eletjatek_pwa mappa tartalmát egy HTTPS-t támogató statikus tárhelyre.
2. Nyisd meg a webcímet Androidon Chrome böngészőben.
3. A böngésző menüjében válaszd az „Alkalmazás telepítése” vagy „Hozzáadás a kezdőképernyőhöz” lehetőséget.
4. Ezután saját ikonnal, önálló ablakban indítható.

PONTOZÁS
- A ponttárca nulláról indul.
- Minden bejelölt alkalom az adott tevékenység pontértékét adja.
- Ha 7 teljes napig nincs aktivitás, a tárca 2%-kal csökken; minden további teljes 7 nap után újabb 2%-os csökkenés történik.
- A levonást az alkalmazás a következő megnyitáskor számolja el, nem kell a háttérben futnia.
- Új aktivitáskor az inaktivitási időszak újraindul.
- A szint az összes megszerzett XP alapján emelkedik, az erózió nem csökkenti.

ADATOK
Az adatok az adott böngésző/telefon helyi tárhelyén vannak (localStorage). Böngészőadatok törlése vagy az alkalmazás tárhelyének törlése adatvesztést okozhat. Ezért rendszeresen használd az „Adatok mentése fájlba” funkciót. A mentés másik telefonra is visszatölthető.

A csomag nem tartalmaz felhasználói fiókot vagy felhőszinkronizálást.
