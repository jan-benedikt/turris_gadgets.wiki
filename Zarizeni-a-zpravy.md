# Zařízení a jejich zprávy

Tento rozcestník převádí souhrnný referenční manuál do samostatných stránek pro
každou periferii. Zápis `?` ve formátu zprávy znamená hodnotu doplněnou zařízením;
`XXXXXXXX` je osmimístná dekadická 24bitová adresa periferie.

| Zařízení | Funkce | Zprávy a stavy |
| --- | --- | --- |
| [Turris Dongle](Turris-Dongle) | USB CDC ↔ rádio 868,5 MHz | příkazy, sloty, vysílání stavového paketu |
| [AC-82](AC-82) | přijímač 2× relé 230 V | přijímač; vlastní příchozí zprávy nejsou v referenčním manuálu popsány |
| [AC-88](AC-88) | dálkově ovládaná zásuvka | `RELAY` |
| [JA-80L](JA-80L) | interní siréna | `BUTTON`, `TAMPER`, `BEACON`, `BLACKOUT` |
| [JA-81M](JA-81M) | univerzální rozhraní | `SENSOR`, `TAMPER`, `BEACON`, `ACT`, `LB` |
| [JA-82SH](JA-82SH) | detektor otřesu nebo náklonu | `SENSOR`, `TAMPER`, `BEACON`, `ACT`, `LB` |
| [JA-83M](JA-83M) | magnetický detektor mini | `SENSOR`, `TAMPER`, `BEACON`, `ACT`, `LB` |
| [JA-83P](JA-83P) | PIR detektor | `SENSOR`, `TAMPER`, `BEACON`, `ACT`, `LB` |
| [JA-85ST](JA-85ST) | detektor kouře a teploty | `SENSOR`, `BUTTON`, `TAMPER`, `DEFECT`, `BEACON`, `ACT`, `LB` |
| [RC-86K](RC-86K) | dálkový ovladač | `ARM`, `PANIC`, `LB` |
| [TP-82N](TP-82N) | termostat | `SET`, `INT`, `LB` |

Společný obal všech přijatých zpráv je:

```text
[XXXXXXXX] PRODUCT... MESSAGE...
```

Úplný původní výklad, včetně sériových rozsahů, správy slotů a vysílacího
příkazu, je v [referenčním manuálu](Referencni-manual).
