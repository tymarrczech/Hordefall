# Hordefall

Mobilní 3D roguelike v pohledu shora ve stylu Vampire Survivors. Hraje se v prohlížeči na telefonu i na počítači, česky i anglicky.

- 20 map, každá na 20 minut, nepřátelé chodí ve vlnách
- pět obtížností, režim Hyper a nekonečný režim
- 12 postav, každá s vlastní schopností, pasivkou a vlastním stromem dovedností
- 18 zbraní s evolucemi
- výbava v šesti vzácnostech, vidět přímo na postavě jako brnění
- nekonečná úroveň účtu se skiny postavy, brnění a schopností
- víc účtů na jednom zařízení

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

## Ukládání

Postup se ukládá do úložiště prohlížeče (localStorage) zvlášť pro každý účet. Každé zařízení a prohlížeč má tedy vlastní uložené hry.
