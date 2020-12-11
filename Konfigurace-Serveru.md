
[server_config](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/resources/cz/inovatika/arup/digiarchiv/web/server_config.json)  

Nekolik konfiguracnich klicu:
      
`"solrhost": "http://localhost:8983/solr/"`   URL adresa SOLRu   
`"solrRels" : "http://localhost:8983/solr/"` URL adresa SOLRu pro core soubor. Dava moznost rozdelit na dva servery   
`"OAI": {  `
         `"url": "https://api.aiscr.cz/dapro/oai" `  URL adresa OAI service v AMCR API serveru  
         `"sets": ...   `
`},`  
Tady jsou grupovane vlastno pro indexace   
  
       "imagesDir": "/home/alberto/Projects/ARUP/data/",   // Slozka obsahujuci originalni soubory   
       "thumbsDir": "/home/alberto/.amcr/thumbs/",  // Slozka obsahujuci generovane nahledy    
       "thesauriDir": "/home/alberto/.amcr/thesauri/",  // Slozka obsahujici csv soubory pro preklady      
       "dynamicThumbs": false,  // Maji li se generovat nahledy dynamicky, v pripade ze nexistuje. Muze zpusobit zpomaleny serveru pro moc velke soury   
       "thumbWidth": 100, // Sirka nahledu v seznamu vysledku   
       "thumbHeight": 100, // Vyska nahledu v seznamu vysledku   
       "mediumHeight": 1000,  // Vyska nahledu v dialogu prochazeni souboru   
       "watermark.alpha": 0.5, // Uroven pruhlednosti generovaneho watermark  
       "sessionTimeout": 300, // Timeout ve vterinach pro odhalseni uzivatele  
       "indexSecLevel": "E",  // Minimalni pristupnost prihlaseneho uzivatele pro indexaci  

  "translations": {  
    "jazyk_dokumentu": {  
      "heslar": "jazyk_dokumentu",  
      "label": "caption"  
    },  
    "typ_dokumentu": {  
      "heslar": "typ_dokumentu",  
      "label": "caption"  
    },  
    ...
  },

  "amcrapi": {
    "url":"http://api.archeologickamapa.cz/xmlrpc/0/?t=600",
    "user": "",
    "pwd": ""
  },
  "indexFieldsByType": {
    "dokument": [
      "ident_cely",
      
        "typ_dokumentu",
        "material_originalu",
        "rada",
        "autor",
        "rok_vzniku",
        "organizace",
        "datum_zverejneni",
        "jazyk_dokumentu",
      
        "ulozeni_originalu",
        "child_soubor",
        "kategorie",
        "soubor_nazev",
        "soubor_uzivatelske_oznaceni",
        "jednotka_dokumentu_ident_cely",
        "jednotka_dokumentu_vazba_akce",
        "komponenta_parent",
        "komponenta_ident_cely",
        "komponenta_areal",
        "nalez_druh_nalezu",
        "nalez_kategorie",
        "nalez_specifikace",
        "f_aktivita",
        "pian_id",
      "popis",
      "poznamka", "typ_dokumentu_posudek","oznaceni_originalu", "extra_data_region"
      
    ],

    "akce": [
      "ident_cely",
      "poznamka",
      "okres",
      "katastr",
      "dalsi_katastry",
      "vedouci_akce",
      "organizace",
      "organizace_ostatni",
      "vedouci_akce_ostatni",
      "hlavni_typ",
      "vedlejsi_typ",
      "datum_zahajeni_v",
      "datum_ukonceni_v",
      "lokalizace",
      "ulozeni_nalezu"
    ],
    "lokalita": [
      "ident_cely",
      "okres",
      "katastr",
      "dalsi_katastry",
      "typ_lokality",
      "vedouci_akce",
      "vedlejsi_typ",
      "vedouci_akce_ostatni",
      "organizace_ostatni",
      "nazev",
      "druh",
      "popis",
      "poznamka"
    ],
    "projekt": [
      "ident_cely",
      "typ_projektu",
      "okres",
      "katastr",
      "dalsi_katastry",
      "podnet",
      "lokalita",
      "parcelni_cislo",
      "planovane_zahajeni",
      "vedouci_projektu",
      "organizace_prihlaseni",
      "uzivatelske_oznaceni",
      "kulturni_pamatka",
      "nkp_cislo",
      "nkp_popis"
    ],
    "samostatny_nalez": [
      "ident_cely",
      "inv_cislo",
      "okres",
      "hloubka",
      "nalezove_okolnosti",
      "obdobi",
      "presna_datace",
      "druh",
      "specifikace",
      "poznamka",
      "nalezce",
      "predano_organizace",
      "katastr",
      "lokalizace",
      "projekt_id"
    ]
  },
  "kategoriet": {
    "nálezová zpráva": "texty",
    "příloha NZ/ZAA": "texty",
    "expertní posudek": "texty",
    "restaurátorská zpráva": "texty",
    "investorská zpráva": "texty",
    "hlášení/ZAA": "texty",
    "text jiný": "texty",
    "kresba předmětu": "texty",
    "data analytická": "ddata",
    "data geodetická": "ddata",

    "data geofyzikální": "ddata",
    "data GPS": "ddata",
    "data terénního výzkumu": "ddata",
    "data vektorového plánu": "ddata",
    "foto krajiny": "foto",
    "foto lokality": "foto",
    "foto výzkumu/sondy": "foto",
    "foto osobní": "foto",
    "foto osobní (mimo ter. výzkum)": "foto",
    "foto pracovní": "foto",
    "foto objektu": "foto",
    "foto předmětu": "foto",
    "foto mikro": "foto",
    "foto konzervace": "foto",
    "foto události": "foto",

    "letfoto krajiny": "lfoto",
    "letfoto lokality": "lfoto",
    "letfoto výzkumu": "lfoto",
    "letfoto vegetačních příznaků": "lfoto",
    "letfoto půdních příznaků": "lfoto",
    "letfoto sněžných příznaků": "lfoto",
    "letfoto stínových příznaků": "lfoto",

    "plán regionu": "mplany",
    "plán lokality": "mplany",
    "plán výzkumu": "mplany",
    "plán sondy": "mplany",
    "plán objektu": "mplany",
    "mapa": "mplany",
    
    "3D – textura": "ddata3d",
    "3D – rekonstrukce": "ddata3d",
    "3D – dokumentace": "ddata3d",
    
    "-": "neuvedeno"
  },
  
  "pasSecuredFields": ["lokalizace", "katastr"]
}
