ÉLETJÁTÉK – telepíthető PWA alkalmazás (v2.0)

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
- Ha 1 teljes napig nincs aktivitás, a tárca 2%-kal csökken; minden további teljes nap után újabb 2%-os csökkenés történik.
- A levonást az alkalmazás a következő megnyitáskor számolja el, nem kell a háttérben futnia.
- Új aktivitáskor az inaktivitási időszak újraindul.
- A globális szint az összes megszerzett XP alapján emelkedik, az erózió nem csökkenti.

ÚJ FUNKCIÓK v2.0
- **Havi naptár** a tevékenységnapló felett: a háttérben színezve látszik, mely napokon volt tevékenység.
- **Napok színezése kategóriák szerint**:
  - 1 kategória (pl. csak Meditáció): a nap háttere az adott színnel (kék/zöld/piros)
  - 2 kategória: a nap felében-kettében a két színnel
  - 3 kategória: a nap harmadokban a három színnel
- **Külön szintek kategóriánként**: Meditáció, Mozgás, Egészség mindegyike külön fejlődik (Felfedező → Tanuló → Gyakorló → Haladó → Mester).
- **Hónap lapozás**: bal/jobb nyíllal visszaléphetőség minimum 3 hónapig.

ADATOK
Az adatok az adott böngésző/telefon helyi tárhelyén vannak (localStorage). Böngészőadatok törlése vagy az alkalmazás tárhelyének törlése adatvesztést okozhat. Ezért rendszeresen használd az „Adatok mentése fájlba” funkciót. A mentés másik telefonra is visszatölthető.

A csomag nem tartalmaz felhasználói fiókot vagy felhőszinkronizálást.
