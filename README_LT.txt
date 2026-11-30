GPS PHOTO – WEB PROGRAMĖLĖ (Windows + iPhone)

Ši versija veikia iPhone Safari naršyklėje, todėl Xcode ir Mac nereikia.
Ji gauna GPS vietą, atidaro telefono kamerą, uždeda koordinates ant nuotraukos ir pateikia iOS bendrinimo langą.

SVARBU:
- GPS naršyklėje veikia tik saugiame HTTPS puslapyje (arba localhost).
- iPhone Safari bendrinimo lange pasirink „Save Image“ / „Išsaugoti vaizdą“, kad nuotrauka patektų į Photos.
- Tai prototipas. Prieš naudojant darbui patikrink koordinates ir nuotraukų išsaugojimą.

PAPRASČIAUSIAS NEMOKAMAS PUBLIKAVIMAS PER GITHUB PAGES:
1. Windows kompiuteryje išarchyvuok GPSPhoto_WebApp.zip.
2. Prisijunk prie github.com arba susikurk nemokamą paskyrą.
3. Sukurk naują viešą (Public) repository, pvz. gps-photo.
4. Įkelk į repository tris failus: index.html, manifest.json, sw.js.
5. Repository pasirink Settings → Pages.
6. „Build and deployment“ pasirink „Deploy from a branch“.
7. Branch pasirink „main“, aplanką „/(root)“, spausk Save.
8. Palauk, kol GitHub Pages pateiks puslapio adresą (jis bus rodomas tame pačiame Pages lange).
9. Atidaryk tą HTTPS adresą iPhone Safari.
10. Paspausk Share → Add to Home Screen (Pridėti prie pradžios ekrano).

NAUDOJIMAS:
1. Atidaryk GPS Photo iš pagrindinio ekrano arba Safari.
2. Paspausk „Nustatyti GPS vietą“ ir leisk naudoti vietą.
3. Paspausk „Fotografuoti“ ir leisk naudoti kamerą.
4. Nufotografuok.
5. Paspausk „Išsaugoti / bendrinti nuotrauką“.
6. iOS bendrinimo lange pasirink „Save Image“ / „Išsaugoti vaizdą“.

Dizainas:
- Juoda pusiau permatoma juosta per visą nuotraukos plotį.
- Balti koordinatės skaitmenys.
- 6 skaitmenys po kablelio.
