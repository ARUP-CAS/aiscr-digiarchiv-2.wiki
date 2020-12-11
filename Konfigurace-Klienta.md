Vychozi konfigurace klienta se nachazi:   
[https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/config.json](https://github.com/ARUP-CAS/aiscr-digiarchiv-2/blob/main/web/src/main/ng/src/assets/config.json)  

Konfigurace mapy:  
Pod klicem "mapOptions" najdeme vlasnosti pro zobrazeni mapy:    
      `"zoom": 8`  
      `"centerX": 49.803`    
      `"centerY": 15.496`,  
Vychozi zoom a polohy mapy. Odpovida celou CR  

`"maxZoom": 19` Maximalni zoom. 19 pro OpenStreetMap  
`"hitZoomLevel": 16` Zoom pri otevreni mapy na konkretni zaznam  

  
Sekce `"heatmapOptions"` kontroluje podobu heatmap, gradienty, pruhlednost, prumer...  
  
V sekci `"sorts"` definujeme moznosti razeni vysledku podle entity.  
  
`"selRows": [10, 20, 50]` Seznam poctu vysledku na strance  
`"defaultRows": 50` Vychozi pocet vysledku na strance  
  
  
`"exportRowsLimit": 1000`, Maximalni pocet zaznamu pri exportu  
  
V sekci `"filterFields"` definujeme seznam volnych filtru a jeho typ. "field" je nazev pole v indexu. Typ muze byt "text", "number", "date" a "boolean"    

    


