# Dokumentace lokalizace aplikace

## Podporované jazykové mutace
Aplikace podporuje dva jazyky:
- **Čeština**
- **Angličtina**

## Typy lokalizace
Lze rozlišit dva základní typy lokalizace:
1. **Rozhraní** (UI)
2. **Data**

## Výchozí konfigurace lokalizace rozhraní
Výchozí lokalizační soubory rozhraní se nacházejí na následujících odkazech:
- **Čeština**: [cs.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/cs.json)
- **Angličtina**: [en.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/en.json)

### Přepis výchozích hodnot
Hodnoty z výchozích souborů lze přepsat vytvořením vlastních lokalizačních souborů v konfiguračním adresáři aplikace.

### Nastavení konfiguračního adresáře
Konfigurační adresář lze definovat následujícími způsoby:
1. **Přidání proměnné prostředí při spuštění Tomcatu**  
   Příklad:  
   ```bash
   -Damcr_app_dir=/var/lib/digiarchiv
   ```
2. **Nastavení kontextové vlastnosti v souboru META-INF aplikace**  
   Příklad:  
   ```xml
   <Parameter name="app_dir" override="false" value="/var/lib/digiarchiv"/>
   ```
3. **Výchozí adresář**  
   Pokud není nastaven jinak, aplikace použije adresář `~/.amcr`.

### Priorita lokalizačních souborů
Pokud v konfiguračním adresáři existují soubory `/app_adresar/i18n/cs.json` a `/app_adresar/i18n/en.json`, mají tyto soubory vyšší prioritu než výchozí lokalizační soubory.

## Lokalizace dat
Hesláře jsou překládány na základě dat poskytovaných systémem AMČR prostřednictvím indexace.
