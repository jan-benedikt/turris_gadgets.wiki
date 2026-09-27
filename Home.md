# Turris Gadgets pro Home Assistant

Turris Gadgets je vlastní integrace pro současné verze Home Assistantu. Připojuje
USB rozhraní Turris Dongle přímo přes sériový port a zpřístupňuje registrované
periferie Jablotron jako zařízení a entity Home Assistantu. Komunikace probíhá
lokálně, bez cloudové služby.

> Integrace byla úspěšně ověřena s reálným hardwarem Turris Gadgets, včetně
> příjmu zpráv z periferií a ovládání vysílaných výstupů.

## Začínáme

1. [[Instalace a nastavení|Instalace-a-nastaveni]]
2. [[Podporovaná zařízení a entity|Podporovana-zarizeni-a-entity]]
3. [[Řešení problémů|Reseni-problemu]]

## Hlavní funkce

- nastavení přes uživatelské rozhraní Home Assistantu;
- lokální push komunikace rychlostí 57 600 Bd;
- načtení všech 32 registračních slotů při spuštění;
- automatické obnovení spojení po odpojení USB;
- binární senzory kontaktu, pohybu, otřesu, kouře, sabotáže, baterie,
  výpadku napájení a stavu relé;
- aktuální a nastavená teplota termostatu TP-82N;
- události ovladače RC-86K a tlačítka sirény JA-80L;
- výstupy PGX a PGY;
- hlasitý alarm a pomalé či rychlé pípání sirény;
- volitelný registrační signál pro přijímače;
- české a anglické názvy a nastavení.

## Původní dokumentace

Wiki obsahuje také původní technický manuál Turris Gadgets. Popisuje komunikační
protokol, zprávy periferií a historické integrace:

- [[Původní dokumentace Turris Gadgets|Puvodni-dokumentace]]
- [[Referenční manuál protokolu|Referencni-manual]]
- [[Zařízení a jejich zprávy|Zarizeni-a-zpravy]]
- [[Historický návod pro Home Assistant|Home-Assistant-historicky]]
- [[Historický návod pro Domoticz|Domoticz-historicky]]

Historické návody nepopisují současné nastavení integrace. Pro novou instalaci
použijte [[Instalaci a nastavení|Instalace-a-nastaveni]].
