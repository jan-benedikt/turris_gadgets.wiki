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

## Periferie nebo entity chybí

Integrace při načtení čte všech 32 slotů donglu. Ověřte, že je periferie ve slotu
skutečně registrovaná, a poté integraci znovu načtěte. Model periferie se určuje
podle rozsahu její 24bitové adresy.

Senzor **Naposledy přijato** a tlačítko **Odeslat registrační signál** jsou ve
výchozím stavu vypnuté. V případě potřeby je povolte v registru entit.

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

## Protokolový log

Na kartě integrace otevřete **Nastavit** a dočasně zapněte **Zapisovat surovou
protokolovou komunikaci**. Přijaté řádky jsou označené `RX`, odeslané `TX`.

Log může být velmi častý a obsahuje identifikátory periferií. Před veřejným
sdílením jej zkontrolujte a po dokončení diagnostiky tuto volbu vypněte.

## Hlášení chyby

Chyby hlaste v
[GitHub Issues](https://github.com/jan-benedikt/turris_gadgets/issues). Uveďte
verzi Home Assistantu, verzi firmwaru donglu, způsob instalace a relevantní část
logu bez citlivých údajů.
