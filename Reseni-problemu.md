# Řešení problémů současné integrace

## Integraci nelze přidat

Při nastavení se musí podařit otevřít sériový port a získat verzi firmwaru
donglu. Zkontrolujte:

- zda je Turris Dongle fyzicky připojený;
- zda zadaná cesta k portu existuje;
- zda Home Assistant smí zařízení číst a zapisovat do něj;
- zda port právě nepoužívá jiná aplikace;
- zda je zařízení předané do kontejneru nebo virtuálního stroje;
- zda používáte správnou stabilní cestu z `/dev/serial/by-id/`.

## Po restartu se změnil sériový port

Cesty jako `/dev/ttyUSB0` se mohou měnit. V nastavení integrace proto používejte
cestu z `/dev/serial/by-id/`, pokud ji systém nabízí.

Novou cestu lze zadat volbou **Překonfigurovat** v nabídce integrace. Spojení se
před uložením ověří; integraci není nutné odstranit.

## Periferie nebo entity chybí

Integrace při načtení čte všech 32 slotů donglu. Otevřete panel **Turris
Gadgets** a ověřte, že je periferie skutečně uložená v některém slotu. Po přidání
nebo odebrání čidla přes panel se entity změní okamžitě. Model periferie se
určuje podle rozsahu její 24bitové adresy. Pokud je model neznámý nebo chybný,
vyberte správný model přímo v řádku slotu.

Senzor **Naposledy přijato** a tlačítko **Odeslat registrační signál** jsou ve
výchozím stavu vypnuté. V případě potřeby je povolte v registru entit.

## Živý monitor nevidí nové čidlo

Jde o omezení firmwaru donglu. Přes USB předává pouze zprávy čidel, která už
jsou uložená v některém registračním slotu. Dosud neregistrované čidlo přidejte
podle posledních osmi číslic kódu na jeho štítku; kód lze v panelu načíst
fotoaparátem nebo zadat ručně.

## Nelze spustit skenování fotoaparátem

Prohlížeč musí podporovat Barcode Detection API a mít povolený přístup k
fotoaparátu. U vzdáleného přístupu je obvykle nutné otevřít Home Assistant přes
HTTPS. Pokud skener není dostupný, opište posledních osm číslic ručně.

## Okamžikový senzor zůstává aktivní

Zprávy bez explicitního pole `ACT` jsou považovány za okamžikové. Integrace je
automaticky vrací do neaktivního stavu po 60 sekundách. Každá další přijatá
zpráva tento interval spustí znovu.

## PGX, PGY nebo siréna neodpovídají skutečnému stavu

Tyto entity mají předpokládaný stav. Zobrazují poslední hodnotu odeslanou Home
Assistantem a nemohou vždy potvrdit, že přijímač rádiový paket skutečně přijal.

## Spojení se po odpojení USB neobnovilo okamžitě

Integrace se připojuje znovu automaticky. Prodleva začíná na jedné sekundě a při
opakovaném neúspěchu se postupně prodlužuje až na 60 sekund. Po úspěšném spojení
se znovu načte firmware a obsah registračních slotů.

Po třech neúspěšných pokusech Home Assistant zobrazí problém v sekci **Opravy**.
Po obnovení spojení se upozornění automaticky odstraní. Pokud se změnila cesta
portu, použijte v nabídce integrace volbu **Překonfigurovat**.

## Protokolový log

Na kartě integrace otevřete **Nastavit** a dočasně zapněte **Zapisovat surovou
protokolovou komunikaci**. Přijaté řádky jsou označené `RX`, odeslané `TX`.

Log může být velmi častý a obsahuje identifikátory periferií. Před veřejným
sdílením jej zkontrolujte a po dokončení diagnostiky tuto volbu vypněte.

## Hlášení chyby

Před hlášením lze z nabídky integrace stáhnout anonymizovanou diagnostiku.
Neobsahuje ID čidel, surové RF zprávy ani cestu sériového portu.

Chyby hlaste v
[GitHub Issues](https://github.com/jan-benedikt/turris_gadgets/issues). Uveďte
verzi Home Assistantu, verzi firmwaru donglu, způsob instalace a relevantní část
logu bez citlivých údajů.
