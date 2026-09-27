# Podporovaná zařízení a entity

Každá registrovaná periferie se v Home Assistantu zobrazí jako samostatné
zařízení připojené přes Turris Dongle. Název zařízení obsahuje model a
osmimístný identifikátor periferie.

Všechny periferie mají diagnostický senzor **Naposledy přijato**. Tento senzor je
ve výchozím stavu vypnutý v registru entit a lze jej podle potřeby povolit.

## Entity Turris Donglu

| Entita | Typ | Chování |
| --- | --- | --- |
| PGX | přepínač | Odesílá stav výstupu PGX |
| PGY | přepínač | Odesílá stav výstupu PGY |
| Hlasitý alarm | siréna | Ovládá příznak `ALARM` |
| Pípání | siréna | Podporuje tóny `slow` a `fast` |
| Odeslat registrační signál | tlačítko | Odešle krátký registrační impulz; ve výchozím stavu vypnuto |

PGX, PGY a obě sirény používají předpokládaný stav. Home Assistant zobrazuje
poslední stav odeslaný integrací; nejde o potvrzení fyzického stavu přijímače.
Každý stavový paket se odesílá třikrát s náhodnou prodlevou 200–500 ms.

## Entity periferií

| Model | Hlavní entity | Diagnostické a doplňkové entity |
| --- | --- | --- |
| JA-81M | Kontakt | Sabotáž, Nízká baterie, Naposledy přijato |
| JA-83M | Kontakt | Sabotáž, Nízká baterie, Naposledy přijato |
| JA-83P | Pohyb | Sabotáž, Nízká baterie, Naposledy přijato |
| JA-82SH | Otřes | Sabotáž, Nízká baterie, Naposledy přijato |
| JA-85ST | Kouř | Sabotáž, Nízká baterie, Naposledy přijato |
| JA-80L | Akce (`press`), Výpadek napájení | Sabotáž, Naposledy přijato |
| RC-86K | Akce (`arm`, `disarm`, `panic`) | Nízká baterie, Naposledy přijato |
| TP-82N | Aktuální teplota, Nastavená teplota | Nízká baterie, Naposledy přijato |
| AC-88 | Relé | Naposledy přijato |

AC-82 je přijímač a nevytváří vlastní příchozí senzorovou entitu. Ovládá se
pomocí výstupů PGX nebo PGY podle způsobu registrace přijímače.

## Stavové a okamžikové zprávy

Zprávy s explicitní hodnotou `ACT:0` nebo `ACT:1` nastavují odpovídající stav.
Pokud okamžiková zpráva `SENSOR` nebo `TAMPER` hodnotu `ACT` neobsahuje,
integrace entitu aktivuje a po 60 sekundách ji automaticky vypne.

Události ovladače a tlačítka jsou reprezentovány entitou typu **Událost**.
Poslední typ události je dostupný jako `event_type`; nová událost zároveň změní
časový stav entity, takže ji lze použít jako spouštěč automatizace.

Úplný formát zpráv jednotlivých periferií je uveden v
[[referenčním manuálu|Referencni-manual#prijem_zprav_z_periferii]].
