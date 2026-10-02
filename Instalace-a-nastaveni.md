# Instalace a nastavení současné integrace

## Požadavky

- Home Assistant 2026.9 nebo novější;
- USB rozhraní Turris Dongle;
- přístup Home Assistantu k sériovému zařízení;
- oprávnění procesu nebo kontejneru otevřít zvolený sériový port.

Integrace používá balíček `pyserial-asyncio-fast` a komunikuje s donglem rychlostí
57 600 Bd v režimu 8N1.

## Instalace přes HACS

Repozitář je možné přidat do HACS jako vlastní repozitář typu **Integration**:

```text
https://github.com/jan-benedikt/turris_gadgets
```

Po stažení integrace restartujte Home Assistant.

## Ruční instalace

Zkopírujte celý adresář:

```text
custom_components/turris_gadgets
```

do adresáře `custom_components` v konfiguraci Home Assistantu a Home Assistant
restartujte. Výsledná cesta musí být:

```text
<config>/custom_components/turris_gadgets/manifest.json
```

## Zpřístupnění sériového portu

Na Linuxu se dongle obvykle objeví jako `/dev/ttyUSB0`. Pokud je k dispozici,
použijte stabilní cestu z `/dev/serial/by-id/`; na rozdíl od `/dev/ttyUSB0` se po
restartu nebo připojení dalšího převodníku zpravidla nezmění.

Při provozu Home Assistantu v kontejneru je nutné sériové zařízení předat do
kontejneru. Proces Home Assistantu zároveň musí mít právo zařízení číst a
zapisovat do něj.

## Přidání integrace

1. Otevřete **Nastavení → Zařízení a služby**.
2. Zvolte **Přidat integraci**.
3. Vyhledejte **Turris Gadgets**.
4. Zadejte cestu k sériovému portu.
5. Surové protokolové logování ponechte při běžném provozu vypnuté.

Při uložení integrace otevře port a odešle příkaz `WHO AM I?`. Nastavení uspěje
pouze tehdy, když připojený dongle vrátí verzi firmwaru. Poté integrace načte
všech 32 registračních slotů a vytvoří zařízení a entity.

V současnosti lze v jedné instalaci Home Assistantu nastavit pouze jeden Turris
Dongle. Konfigurace v `configuration.yaml` není potřeba.

## Volby integrace

Na kartě integrace zvolte **Nastavit**. Dostupná je volba **Zapisovat surovou
protokolovou komunikaci**. Po změně volby se integrace znovu načte.

Protokolový log obsahuje identifikátory zařízení a může vytvářet velké množství
záznamů. Zapínejte jej pouze při diagnostice a po zachycení problému jej opět
vypněte.

## Změna sériového portu

V nabídce integrace zvolte **Překonfigurovat**. Zadejte nový sériový port;
integrace jej před uložením otevře a ověří odpověď donglu. Integraci proto není
nutné odstraňovat a znovu přidávat.

## Diagnostika

V nabídce integrace lze stáhnout diagnostická data obsahující stav spojení,
firmware, počet pokusů o nové připojení, počet obsazených slotů a rozpoznané
modely. Diagnostika neobsahuje cestu sériového portu, surové RF zprávy ani ID
periferií.

## Změna registrovaných periferií

Po úspěšném nastavení je v postranním panelu dostupná položka **Turris
Gadgets**. Správce v ní může zobrazit všech 32 slotů, přidat čidlo podle jeho
osmimístného ID, načíst kód fotoaparátem, odebrat jednotlivé čidlo a sledovat
přijaté zprávy v reálném čase. Po změně slotu se příslušné entity přidají nebo
odstraní okamžitě bez znovunačtení celé integrace.

Podrobný postup a omezení firmwaru popisuje stránka
[[Správa periferií|Sprava-periferii]].

Tlačítko **Odeslat registrační signál** je určeno pro přijímače. Ve výchozím
stavu je vypnuté v registru entit a lze je ručně povolit.
