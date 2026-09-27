# RC-86K - Dálkový ovladač

## Zprávy

```text
   [XXXXXXXX] RC-86K ARM:1 LB:?
   [XXXXXXXX] RC-86K ARM:0 LB:?
   [XXXXXXXX] RC-86K PANIC LB:?
```

<a id="poznamky"></a>
#### Poznámky:

- `ARM:1` = Událost zajištění
- `ARM:0` = Událost odjištění
- `PANIC` = Událost tíseň
- `LB:1` = Nízký stav baterie - ano
- `LB:0` = Nízký stav baterie - ne

- Událost PANIC lze vyvolat stiskem obou tlačítek levé / pravé poloviny klíčenky.

- Pozn.: RC-86K se chová jako 2 samostatné dálkové ovladače, z nichž každý vysílá na vlastní adrese. Obě tyto části se liší pouze v bitu č. 20. Pokud byl stav přijatého bitu “0” jedná se o levou polovinu tlačítek, v opačném případě byla stisknuta pravá polovina tlačítek.
