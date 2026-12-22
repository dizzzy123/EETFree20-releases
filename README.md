# Pokladna EET 2.0

Pokladna pro Windows pro živnostníky s jednou pokladnou: vystavení, evidence a tisk účtenek
a jejich odeslání do EET 2.0.

V tomto repozitáři jsou jen hotové verze programu ke stažení, zdrojový kód tu není.

## Stažení

Nejnovější verze: [Releases](https://github.com/dizzzy123/EETFree20-releases/releases/latest),
soubor `PokladnaEET-<verze>.zip`. Soubory `latest.json` a `latest.json.sig` slouží
automatickým aktualizacím, stahovat je nemusíte.

## Instalace

1. Vytvořte novou složku, do které můžete zapisovat, například `C:\PokladnaEET`
   (ne `Program Files`).
2. Rozbalte do ní celý obsah zipu.
3. Spusťte `PokladnaEET.exe`. Javu instalovat nemusíte, je součástí programu.
4. Další postup, hlavně nastavení certifikátu, je v souboru `NAVOD.txt`.

Program není podepsaný certifikátem vydavatele, proto může Windows při prvním spuštění
zobrazit varování SmartScreen.

## Aktualizace

Od verze 0.2.0 se pokladna aktualizuje sama: **Nastavení › Aktualizace**. Před instalací
zálohuje databázi, a když nová verze nenaběhne, vrátí původní program i data.
Přijme jen vydání s platným podpisem.

## Upozornění

Program není produktem Finanční správy. Než začnete odesílat ostré účtenky, vyzkoušejte ho
v testovacím prostředí Playground, které je nastavené jako výchozí.

Do hlášení chyb (Issues) nikdy nevkládejte certifikáty, hesla, databázi ani účtenky
se skutečnými údaji.