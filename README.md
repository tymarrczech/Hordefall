# Hordefall

Mobilní 3D roguelike v pohledu shora ve stylu Vampire Survivors. Hraje se v prohlížeči na telefonu i na počítači, česky i anglicky.

- 20 map, každá na 20 minut, nepřátelé chodí ve vlnách
- pět obtížností, režim Hyper a nekonečný režim
- každý účet je jedna postava jako v RPG: 10 postav na výběr a 2 ultra vzácné, které se odemknou vysokými úrovněmi
- každá postava má vlastní schopnost, pasivku a vlastní strom dovedností
- 18 zbraní s evolucemi
- výbava v šesti vzácnostech, vidět přímo na postavě jako brnění
- nekonečná úroveň účtu se skiny postavy, brnění a schopností
- víc účtů na jednom zařízení, za jinou postavu se hraje v nové hře

## Spuštění

Celá hra je v jednom souboru `index.html`. Stačí ho otevřít v prohlížeči. Potřebuje připojení k internetu, protože knihovnu three.js a písma načítá z CDN.

## Zveřejnění přes GitHub Pages

1. Nahraj obsah této složky do repozitáře na GitHubu.
2. V repozitáři otevři **Settings → Pages**.
3. Jako zdroj vyber **Deploy from a branch**, větev `main` a složku `/ (root)` a ulož.
4. Za minutu dvě bude hra běžet na adrese `https://<tvoje-jméno>.github.io/<název-repozitáře>/`.

## Úpravy

Zdrojový kód je rozdělený do souborů ve složce `src`. Po úpravě sestav nový `index.html` příkazem:

```
python3 build.py
```

Skript spojí `src/a_head.html` a všechny soubory `src/*.js` v abecedním pořadí do jednoho souboru.

## Verze a „Co je nového“

Aktuální verze je **Beta 1.0.12**. Hlavním jazykem hry je angličtina, češtinu si hráč zapne v Nastavení. Každý update dostane další číslo (Beta 1.0.1, Beta 1.0.2 …) a záznam nahoře v souboru `src/b_news.js`. Každá novinka se tam píše anglicky (hlavní jazyk) a česky. Hráč, který už hrál, pak po příchodu do menu jednou uvidí okno „Co je nového“. Znovu si ho může otevřít v Nastavení → Verze hry.

## Ukládání

Postup se ukládá do úložiště prohlížeče (localStorage) zvlášť pro každý účet. Rozehraná výprava se ukládá každých pár sekund a při zavření hry, takže po znovuotevření v ní jde pokračovat.

## Přihlášení přes Google (hraní na více zařízeních)

Když je vyplněný soubor `firebase-config.js`, objeví se na obrazovce účtů tlačítko **Přihlásit přes Google**. Po přihlášení se účty, postup i rozehraná výprava ukládají do Firebase a na jiném telefonu stačí se přihlásit stejným účtem Google. Bez vyplněného souboru hra funguje jako dřív, jen s ukládáním v zařízení.

Nastavení Firebase (zdarma, tarif Spark):

1. Na <https://console.firebase.google.com> vytvoř projekt (Google Analytics nejsou potřeba).
2. **Build → Authentication → Get started → Sign-in method → Google** zapni a ulož.
3. **Authentication → Settings → Authorized domains → Add domain** a přidej `<tvoje-jméno>.github.io`.
4. **Build → Firestore Database → Create database**, edice Standard, umístění v Evropě (např. `eur3`), režim **production**.
5. Ve Firestore na kartě **Rules** nahraď pravidla tímto a klikni na **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /data/users/{uid}/{doc=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

6. **Project settings (ozubené kolo) → General → Your apps → ikona `</>`**, zaregistruj webovou aplikaci (Firebase Hosting nezaškrtávej) a zkopíruj úryvek `const firebaseConfig = { … };`.
7. Vlož ho do souboru `firebase-config.js` v repozitáři a ulož (Commit changes).

Hodnoty v `firebaseConfig` nejsou tajné, data chrání pravidla z bodu 5: každý hráč vidí a mění jen svoje vlastní uložení.

## Povrchy (grafika.json)

Soubor `grafika.json` musí ležet vedle `index.html`. Jsou v něm modely zbrojí a naskenované povrchy země, kamene, kůry, látky, kůže a kovu z webu [Poly Haven](https://polyhaven.com) (licence CC0, volné použití). Když chybí, hra funguje dál s původními kreslenými povrchy.
