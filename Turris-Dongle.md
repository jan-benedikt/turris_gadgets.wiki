# Turris Dongle

Turris Dongle propojuje hostitele přes virtuální sériový port USB CDC s
periferiemi na frekvenci 868,5 MHz. Detailní popis je v
[referenčním manuálu](Referencni-manual#komunikace_s_modulem).

## Sériový port

- rychlost 57 600 Bd;
- 8 datových bitů, bez parity, 1 stop bit (8N1);
- ASCII protokol;
- příkaz hostitele má tvar `\x1B CONTENT \n`;
- odpověď či asynchronní zpráva modulu má tvar `\n CONTENT \n`;
- ukončení `\r\n` je na vstupu přijato, znak `\r` se ignoruje.

Po připojení se modul hlásí zprávou:

```text
TURRIS DONGLE V#.# RESET
```

## Identifikace

```text
WHO AM I?
```

Odpověď:

```text
TURRIS DONGLE V#.#
```

Neplatný příkaz vrací `ERROR`.

## Sloty periferií

Dongle ukládá nejvýše 32 registrovaných periferií ve slotech `00` až `31`.

```text
ERASE ALL SLOTS
SET SLOT:XX [YYYYYYYY]
SET SLOT:XX [--------]
GET SLOT:XX
```

`YYYYYYYY` je dekadická 24bitová adresa. Zápis s osmi pomlčkami zařízení ze
slotu odebere. Detailní odpovědi jsou v části
[Registrace a správa periferií](Referencni-manual#registrace_a_sprava_periferii).

## Vysílání stavového paketu

```text
TX ENROLL:E PGX:X PGY:Y ALARM:A BEEP:BBBB
```

`E`, `X`, `Y` a `A` jsou hodnoty `0` nebo `1`; `BBBB` je `NONE`, `SLOW` nebo
`FAST`. Původní manuál doporučuje paket vyslat třikrát s náhodnou mezerou
200–500 ms. Současnou změnu PGX a PGY doporučuje rozdělit do dvou relací s
minimálně sekundovým odstupem kvůli možným rádiovým kolizím AC-88.
