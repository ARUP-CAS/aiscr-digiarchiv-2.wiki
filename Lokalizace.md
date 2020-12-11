Aplikace podporuje dva jazykove mutaci: cestina a anglictina.  
  
Lze rozslisovat dva typy lokalizace: rozhrani a data.  
  
Vychozi kofiguraci pro rozhrani je v souborech:  
    - Pro cesky jazyk: [https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/cs.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/cs.json)  
    - Pro anglicky jazyk: [https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/en.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/i18n/en.json)  

Lokalizace dat je ulozena v indexu ("translation"). Zdroj pro lokalizace jsou csv soubory ulozene v adresari konfigurovanem v klice "thesauriDir".  
  
Je mozne prepsat dane hodnoty v konfiguracnim adresare aplikace. Konfiguracni adresar lze definovatnasledujicim zpusobem:  
    - Pridani promeny prostredi pri startovani tomcatu. Napr.: -Damcr_app_dir=/var/lib/digiarchiv  
    - Nastaveni kontextovou vlasnosti v META-INF aplikace. Napr: \<Parameter name="app_dir" override="false" value="/var/lib/digiarchiv"/\>  
    - Vychozi adresar je ~/.amcr  

Pokud soubory /app_adresar/i18n/cs.json a en.json existujou, hodnoty klicu v tech souborech maji prednost pred vychozimi.  
  
