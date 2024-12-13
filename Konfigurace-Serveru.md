

Vychozi konfigurace serveru se nachazi:
[https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/resources/cz/inovatika/arup/digiarchiv/web/server_config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/resources/cz/inovatika/arup/digiarchiv/web/server_config.json)

Kazdy klic lze prepsat v konfiguracnim adresare mimo aplikaci, pomoci "config.json". Konfiguracni adresar lze definovatnasledujicim zpusobem:
- Pridani promeny prostredi pri startovani tomcatu. Napr.: -Damcr_app_dir=/var/lib/digiarchiv
- Nastaveni kontextovou vlasnosti v META-INF aplikace. Napr: \<Parameter name="app_dir" override="false" value="/var/lib/digiarchiv"/\>
- Vychozi adresar je ~/.amcr
Tento souboru (config.json) musi obsahovat dve hlavni sekce, "server" a "client". Pro nastaveni klienta pouzivame sekci "server".

Nekolik konfiguracnich klicu:
      
`"solrhost": "http://localhost:8983/solr/"`   URL adresa SOLRu   

**OAI konfigurace**
  
```
    "OAI": {
        "baseUrl": "https://api.aiscr.cz"  Zakladni cast URL pro identifikatory v OAI response 
        "metadataPrefixes": ["oai_dc", "oai_amcr"]  Podporovane metadata prefixy
        "recordsPerPage": 100  Pocet zaznamu na OAI strance
        "orderField": "datestamp"  Pole pouzivane pro serazeni vysledku
        "orderDirection": "desc",
        "resumptionTokenExpires": 60  Doba validnost resumptionToken v minutach
        "sets": ["dokument","ext_zdroj","pian","akce","lokalita","archeologicky_zaznam","archeologicky_zaznam:akce","archeologicky_zaznam:lokalita","projekt","samostatny_nalez","heslo","ruian_kraj","ruian_okres","ruian_katastr","organizace",
            "osoba","uzivatel","let", "adb","knihovna_3d"] Seznam validnich setu
    },

    "auth": "https://amcr.aiscr.cz/api/" URL serveru pouzivany pro prihlkaseni uzivatelu
```
 
**Tady jsou nektere vlastnosti pro indexace z Fedory**  

```
    "fedora": {
        "api.point": "https://fedora.aiscr.cz/rest/AMCR/"  URL API Fedory
        "search.point": "https://fedora.aiscr.cz/rest/fcr:search?" URL search API Fedory
        "models":["heslo", "ruian_kraj", "ruian_okres", "ruian_katastr", "organizace", "osoba", "uzivatel", "adb", "pian", "ext_zdroj", "let", "archeologicky_zaznam", "projekt", "samostatny_nalez", "dokument", "deleted"]  Seznam modelu 
        "user": "" Uzivatel ve Fedore
        "pwd": ""  Heslo ve Fedore
        "search_fedora_id_prefix": "AMCR/"
    },

```

**Konfiguraci mail pouzivane pro uzivatelskou zpetnou vazbu**

```
    "mail": {
        "smtp.host": "mail.arup.cas.cz",
        "smtp.port": 25,
        "destMail": "info@amapa.cz",
        "subject": "Digitální archiv AMČR - komentář k záznamu ",
        "smtp.user": "user",
        "smtp.pwd": "heslo"
    },
```

```

  "imagesDir": "/cesta_k_datum/" Slozka obsahujuci originalni soubory   

  "thumbsDir": "/cesta_k_nahledum/"   Slozka obsahujuci generovane nahledy    

  "dynamicThumbs": false`  Maji li se generovat nahledy dynamicky, v pripade ze nexistuje. Muze zpusobit zpomaleny serveru pro moc velke soury   

  "thumbWidth": 100 Sirka nahledu v seznamu vysledku   

  "thumbHeight": 100 Vyska nahledu v seznamu vysledku   

  "mediumHeight": 1000 Rozmer nahledu v dialogu prochazeni souboru   

  "watermark.alpha": 0.5 Uroven pruhlednosti generovaneho watermark  

  "sessionTimeout": 300 Timeout ve vterinach pro odhalseni uzivatele  

  "indexSecLevel": "E" Minimalni pristupnost prihlaseneho uzivatele pro indexaci 

  "allowedIP": [""], Seznam IP adres, pro ktere je indexace povolena bez prihlaseni

  "requestInterval": 30  Minimalni povolena doba v sekundach po podavani dalsi soubor

```


**Seznam facet, ktere jsou chranene podle urovne pristupnosti uzivatelu**

```
    "securedFacets": [
        "f_kategorie", "f_pian_zm10", "projekt_chu_lokalizace", "projekt_parcelni_cislo",
        "projekt_kulturni_pamatka_cislo", "projekt_kulturni_pamatka_popis",
        "akce_lokalizace_okolnosti", "lokalita_nazev", "f_uzivatelske_oznaceni", 
        "adb_uzivatelske_oznaceni_sondy", "adb_trat", "adb_cislo_popisne", "adb_parcelni_cislo", "adb_poznamka", 
        "f_okres", "f_katastr", "adb_vyskovy_bod_typ"],
```

**Mapovani subkategorie dokumentu na home strance**
```
    "kategoriet": {
        "HES-001075": "texty",
        "HES-001076": "texty",
     ...

```

**Konfigurace pole pro indexace a zobrazeni podle entity**
```
   "fields": {
      "common": [
        "ident_cely", "datestamp", "entity", "stav", "pristupnost", "entity"
      ],
     "dokument": {
        "header": [...]
        "detail": [...]
        "facets": [...]
     }
     ...
```