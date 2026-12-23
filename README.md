# Pokladna EET 2.0

Pokladna pro Windows pro živnostníky s jednou pokladnou: vystavení, evidence a tisk účtenek
a jejich odeslání do EET 2.0.

V tomto repozitáři jsou jen hotové verze programu ke stažení, zdrojový kód tu není.

## Stažení

Nejnovější verze: [Releases](https://github.com/dizzzy123/EETFree20-releases/releases/latest),
soubor `PokladnaEET-<verze>-instalator.exe`. Ostatní soubory slouží automatickým aktualizacím
a ruční instalaci, stahovat je nemusíte.

## Instalace

1. Spusťte stažený instalátor. Práva správce nepotřebuje a Javu instalovat nemusíte, je součástí programu.
2. Zvolte složku, nebo nechte navrženou. Pokladna do ní ukládá i nastavení, proto to nesmí být `Program Files`.
3. Další postup, hlavně nastavení certifikátu, je v návodu: nabídka Start › Pokladna EET 2.0 › Návod.

Už pokladnu používáte? Instalátor nepotřebujete, novou verzi nainstalujete přímo v ní (viz Aktualizace).

**Bez instalátoru:** rozbalte celý obsah `PokladnaEET-<verze>.zip` do nové složky, do které můžete zapisovat,
například `C:\PokladnaEET`, a spusťte `PokladnaEET.exe`. Postup je v souboru `NAVOD.txt`.

Program není podepsaný certifikátem vydavatele, proto Windows při spuštění instalátoru zobrazí varování
„Systém Windows ochránil váš počítač“. Pokud jste instalátor stáhli z této stránky, klikněte na
**Další informace** a potom na **Přesto spustit**.

Odinstalace odstraní jen program, databáze s účtenkami, nastavení a certifikáty zůstanou na disku.

## Aktualizace

Od verze 0.2.0 se pokladna aktualizuje sama: **Nastavení › Aktualizace**. Před instalací
zálohuje databázi, a když nová verze nenaběhne, vrátí původní program i data.
Přijme jen vydání s platným podpisem.

## Upozornění

Program není produktem Finanční správy. Než začnete odesílat ostré účtenky, vyzkoušejte ho
v testovacím prostředí Playground, které je nastavené jako výchozí.

Do hlášení chyb (Issues) nikdy nevkládejte certifikáty, hesla, databázi ani účtenky
se skutečnými údaji.