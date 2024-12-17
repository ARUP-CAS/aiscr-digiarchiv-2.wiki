# Dokumentace k aplikaci

## Instalace

Aplikace vyžaduje následující komponenty:

### JavaSDK 11
Pro běh Tomcatu a SOLRu.

### SOLR 8.5
Minimální požadovaná verze SOLRu je 8.0. Je možné aktualizovat SOLR v rámci jedné hlavní verze. Při přechodu na další hlavní verzi je potřeba reindexovat, případně zkontrolovat konfiguraci polí.

- [Konfigurované cores](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/tree/main/solr) je nutné zkopírovat do adresáře `solr_home`.
- Výchozí umístění adresáře `solr_home` je `/solr_home/server/solr`.
- SOLR běží v `standalone` módu.
- Aplikace využívá 5 cores:
  - **entities**: Hlavní index aplikace. Obsahuje všechny entities dostupné v uživatelském rozhraní.
  - **soubor**: Obsahuje informace o souborech.
  - **heslar**: Pomocný index s informacemi z AMCR API.
  - **translations**: Obsahuje překlady dat z CSV souborů.
  - **favorites**: Obsahuje informace o oblíbených položkách uživatelů.

### Tomcat 9
Aplikace běží v JAVA kontejneru Tomcat. Výchozí konfigurace Maven projektu (soubor `pom.xml`) vytvoří aplikaci v kontextu `/amcr` a na portu 8080. Aplikace tedy bude dostupná na adrese:

```
http://localhost:8080/amcr
```

Toto nastavení lze změnit pomocí vlastnosti `context.name` v souboru `pom.xml`.

### Node.js
- Ke stažení: [Node.js](https://nodejs.org/en/download/).
- Minimální požadovaná verze je 12.
- Node.js je nutný pro generování předem renderovaných stránek perzistentních odkazů na serveru.

Proces generování renderovaných stránek lze spustit z adresáře `webapp` (např. `tomcathome/webapps/amcr`) pomocí příkazu:

```
node server/main.js http://localhost:8080/amcr/
```

Poslední parametr obsahuje lokální URL aplikace v Tomcatu.

---

## Indexace

### Entities
Pro indexaci entit aplikace využívá API repozitáře Fedora v AMČR.

#### Full index
```
/api/index/full
```

#### Indexace entit
```
/api/index/entities
```

#### Indexace konkrétní entity
```
/api/index/<název_entity>
```
Příklad: `/api/index/dokument`

### Nahrazení celého indexu
Pro plné nahrazení indexu připojte příkaz:
```
?clean=true
```

---

## Konfigurace

Pro uplatnění nové konfigurace je nutné zavolat:
```
/config?reset=true
```

