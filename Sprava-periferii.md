# Správa periferií v paměti donglu

Po načtení integrace se v postranním panelu Home Assistantu zobrazí položka
**Turris Gadgets**. Rozhraní je dostupné pouze správcům a umožňuje pracovat se
všemi 32 registračními sloty donglu bez ručního odesílání sériových příkazů.

## Přidání čidla

Každé vysílající čidlo má na štítku jedinečný kód. Pro registraci se používá
jeho posledních osm číslic.

1. Otevřete panel **Turris Gadgets**.
2. Zadejte osmimístné ID ručně, nebo zvolte **Skenovat kód fotoaparátem**.
3. Vyberte některý z volných slotů `00` až `31`.
4. Model ponechte na automatickém rozpoznání, nebo jej zvolte ručně.
5. Zvolte **Přidat do donglu**.

Po úspěšném zápisu integrace nové entity přidá okamžitě bez svého znovunačtení.
Obsazený slot nelze omylem přepsat a stejné ID nelze uložit do více slotů.

U rozpoznaných modelů se v přehledu slotů a u jejich entit v Home Assistantu
zobrazuje produktový obrázek dané periferie.

Kamerový skener využívá funkce webového prohlížeče. Přístup k fotoaparátu může
vyžadovat otevření Home Assistantu přes HTTPS a podporu Barcode Detection API.
Pokud funkce není dostupná nebo kód nerozpozná, použijte ruční zadání.

## Odebrání čidla

V přehledu **Paměť donglu** zvolte u příslušného čidla **Odebrat** a potvrďte
akci. Vymaže se pouze vybraný slot. Ostatní registrace zůstanou zachované a
entity odebraného čidla se odstraní z Home Assistantu.

## Oprava rozpoznaného modelu

Model se standardně odvozuje z rozsahu 24bitové adresy periferie. Pokud je
zařízení zobrazené jako neznámé nebo je model určen chybně, vyberte správný
model přímo v řádku obsazeného slotu. Volba se uloží v konfiguraci Home
Assistantu; obsah samotného slotu se tím nezmění. Volbou **Automaticky
rozpoznat** ruční přepsání zrušíte.

## Záloha a obnova slotů

Tlačítko **Stáhnout zálohu** uloží obsazené sloty a případné ruční volby modelů
do lokálního souboru JSON. Soubor obsahuje ID periferií, a proto jej ukládejte
stejně bezpečně jako ostatní zálohy konfigurace domácnosti.

Tlačítkem **Obnovit ze zálohy** vyberete dříve uložený soubor. Po potvrzení se
obsah paměti donglu nahradí obsahem zálohy. Před obnovou doporučujeme vytvořit
aktuální zálohu; firmware neposkytuje atomickou operaci a při odpojení donglu
uprostřed obnovy může být zapsána jen část slotů.

## Živý RF monitor

Tlačítkem **Spustit monitor** zahájíte průběžné zobrazení zpráv přijatých z
čidel. Tabulka se aktualizuje bez obnovování stránky a u každého čidla uvádí:

- osmimístné ID a rozpoznaný model;
- produktový obrázek rozpoznaného modelu;
- čas posledního příjmu;
- počet zachycených zpráv;
- poslední surovou zprávu donglu.

Spuštěním nového monitorování se předchozí výsledky vyčistí. Zastavení ponechá
poslední výsledky zobrazené.

> [!IMPORTANT]
> Firmware Turris Donglu předává přes USB pouze zprávy periferií, které už jsou
> uložené v jeho registračních slotech. Živý RF monitor proto nemůže bezdrátově
> objevit dosud neregistrované čidlo. Pro nové čidlo načtěte kód z jeho štítku
> fotoaparátem nebo zadejte posledních osm číslic ručně.
