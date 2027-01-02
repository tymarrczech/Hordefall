# Hordefall

Mobilní 3D roguelike v pohledu shora ve stylu Vampire Survivors. Hraje se v prohlížeči na telefonu i na počítači, česky i anglicky.

- 20 map, každá na 20 minut, nepřátelé chodí ve vlnách
- Aréna věčnosti: nekonečný ranked režim s Hyperem, měsíčními sezónami, ligami a společným žebříčkem
- 12 typů poškození (oheň, mráz, blesk, světlo, stín…), každá mapa má slabiny a odolnost
- 17 reakcí mezi typy poškození: dvě různé zbraně na jednom nepříteli spustí něco navíc
- bossové se třemi fázemi a vlastním trikem
- oltář, obchodník a rozcestí během výpravy
- denní výzva: stejná mapa, classa i nabídky pro všechny, jeden pokus a žebříček
- pět obtížností, režim Hyper a nekonečný režim
- každý účet je jedna classa jako v RPG: 11 class na výběr, Lovec démonů se odemkne úrovní 300 a Kolos úrovní 400
- každá classa má tři specializace, vlastní schopnosti, výzbroj a strom dovedností
- šest stylů zbraní (aury, projektily, údery zblízka, údery z nebe, pole a pasti, společníci); každá classa i specializace má od každého aspoň šest vlastních zbraní
- 39 komb a 65 pasivních schopností
- šest dungeonů po 30 stupních se vzácnými relikviemi
- buildy: hráč si vybere, co se mu bude ve výpravách nabízet
- přes 1 800 zbraní s evolucemi
- výbava v šesti vzácnostech a na deseti místech, vidět přímo na postavě jako brnění
- šest tematických setů výbavy s bonusy za 2, 4 a 5 kusů
- runy a 22 runových slov, 44 aspektů legendární výbavy, mistrovství zbraní i typů poškození
- pakty, které výpravu ztíží za lepší odměny, a týdenní výzvy
- nekonečná úroveň účtu se skiny postavy, brnění, zbraní a schopností, se stopami a aurami
- víc účtů na jednom zařízení, za jinou classu se hraje v nové hře

## Spuštění

Celá hra je v jednom souboru `index.html`. Stačí ho otevřít v prohlížeči. Knihovna three.js i písma jsou přímo v něm, takže k samotnému hraní nepotřebuje internet. Připojení je potřeba jen pro přihlášení, ukládání do cloudu a žebříčky.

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

Aktuální verze je **1.10.1**. Hlavním jazykem hry je angličtina, češtinu si hráč zapne v Nastavení. Každý update dostane další číslo (1.0.1, 1.0.2 …) a záznam nahoře v souboru `src/b_news.js`. Každá novinka se tam píše anglicky (hlavní jazyk) a česky. Hráč, který už hrál, pak po příchodu do menu jednou uvidí okno „Co je nového“. Znovu si ho může otevřít v Nastavení → Verze hry.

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
    match /seasons/{season}/players/{uid} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == uid
        && request.resource.data.n is string && request.resource.data.n.size() <= 16
        && request.resource.data.tn is number && request.resource.data.tn < 14400
        && request.resource.data.th is number && request.resource.data.th < 14400;
    }
  }
}
```

6. **Project settings (ozubené kolo) → General → Your apps → ikona `</>`**, zaregistruj webovou aplikaci (Firebase Hosting nezaškrtávej) a zkopíruj úryvek `const firebaseConfig = { … };`.
7. Vlož ho do souboru `firebase-config.js` v repozitáři a ulož (Commit changes).

Hodnoty v `firebaseConfig` nejsou tajné, data chrání pravidla z bodu 5: každý hráč vidí a mění jen svoje vlastní uložení.

Část `seasons` v pravidlech je pro společný žebříček. Číst ho může každý, zapisovat jen přihlášený hráč a jen svůj řádek. Pokud jsi Firebase nastavil dřív, vlož pravidla znovu celá a klikni na **Publish**, jinak se žebříček nenačte.

## Anonymní statistiky (posthog-config.js)

Soubor `posthog-config.js` zapíná sběr anonymních údajů přes [PostHog](https://posthog.com) na serverech v EU: model zařízení, plynulost, chyby a průběh výprav. Hra se hráče nejdřív zeptá a bez souhlasu nic neposílá. Vypnout to jde v Nastavení. Když soubor smažeš, sběr se vypne úplně.
