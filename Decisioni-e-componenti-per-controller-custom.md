
# Decisioni

** Lista decisioni / proposte non definitive **

|Argomento|Vantaggio|Svantaggio|
|---|---|---|
| LiPo 1S con uscita 3.7V|meno spazio occupato, ESP32 già con ingresso e BMS LiPo|utilizzare boost step-up non efficienti per arrivare a tensione motori accettabile|
| LiPo 2S con uscita 7.4V|tensione adatta ai motori, necessità di step down per i 3.3V ESP32 (ma su potenze ridicole)|più spazio occupato, BMS dedicato a parte|
|Caricabatteria LiPo integrato|basta un cavo USB-C, una cosa in meno da portarsi|affidabilità|
|Caricabatteria LiPo esterno|sicurezza|smontare la MOC per caricare la batteria, portarsi un oggetto in più|
|Controller integrato|meno collegamenti, meno ingombro?|spazio meno modulare|
|Controller separato da batteria|MOC "low profile"|più connettori|

Note: 
* LEGO nel pacco batteria PF [usava LiPo 2S](https://www.planetdiecast.com/index.php?option=com_zoo&task=category&category_id=470&page=18)
* BuWizz utilizza celle in parallelo 1S2P nel 2.0 ma nell'evoluzione sono passati a 3S nel 3.0

Proposte:

|Argomento| Scelta tecnica|
|--|--|
|Batteria| utilizzare 2 celle in serie. 7.4V è adatta come tensione LEGO (6 x AA NiMh = 7.2V). La perdita di efficienza degli step-up con il motore a carico (fino a 1A) creano problemi di dissipazione. Si possono usare celle a minore densità di energia come in BuWizz, 800/850 mAh, non dovendo convertire.
|Ricarica|BMS apposito e ricarica USB-C. Caricabatterie USB-C sempre disponibili, più facile mettere in carica il treno.|
|Controller| ESP32 C3 ? TBD|
|Driver| DRV8833, breakout board compatta 18,5 * 16 mm|
  
## Problemi

* Connettore ricarica: Probabilmente meglio connettore su coperchio superiore ma tutti i BMS hanno connettore da un lato|


# Analisi Componenti

## Controller

|Scheda|Caratteristiche particolari|Shop|
|------|---------------|----|
|ESP32-DevKit-LiPo Olimex|ESP32 con gestore BMS LiPo e ottima documentazione|[shop](https://www.olimex.com/Products/IoT/ESP32/ESP32-DevKit-LiPo/open-source-hardware)|

## Driver motori

|Driver|Corrente canale continua|Corrente picco|Tensione lavoro|Note|Approfondimenti|
|--|--|--|--|--|--|
|DRV8833|1.2A|2A|2.7-10.8V||[info tecniche](https://www.pololu.com/product/2130)| 
|DRV8835|1.2A|1.5A|0-11V||[info tecniche](https://www.pololu.com/product/2135)|	
|WeMos MotorShield I2C v1.0|1.2A|?|2.5-15V|[riprogrammarlo prima dell'uso](https://hackaday.io/project/18439-motor-shield-reprogramming)|[info tecniche](https://espeasy.readthedocs.io/en/latest/Plugin/P079_WemosMotorshield.html)|
|WeMos MotorShield I2C v2.0|1.2A|3.2A| ?-15V||[info tecniche](https://www.wemos.cc/en/latest/d1_mini_shield/motor.html)|

Note:
* sono tutti a 2 canali
* Altri driver: https://www.pololu.com/category/11/brushed-dc-motor-drivers
* non usare stepper A4988 e DRV8825 perchè hanno tensione operativa oltre 8V quindi non possono essere usati se si usano LiPO 2S.


## Confronto batterie 

### Singola cella (1S, 3.7V)

|Capacità cella mAh|mAh @9V|Wh @9V|ore @0.16A|Prezzo|Formato|€/ Wh @9V|Negozio|
|----|---|---|---|----|---|--------|-----|
|-|400|4.4|2.5|9.99|9V|2.3|[shop](https://www.amazon.it/Trust-Ricaricabile-Caricabatteria-Necessario-Rilevatore/dp/B0FP57X7B5)|
|880|362|3.256|2.26|14|16340|4.3|[shop](https://www.all-batteries.it/batteria-ricaricabile-litio-trustfire-tf-16340-3-7v-880mah-ct-acl9025.html)|
|1400|576|5.18|3.59|5.95|LiPo|1.15|[shop](https://www.olimex.com/Products/Power-Supply/Lipo-battery/)|
|2000|822|7.4|5.14|2.91|LiPo|0.39|[shop](https://hobbyking.com/en_us/turnigy-2000mah-1s-1c-lipoly-w-2-pin-jst-ph-connector.html)|
|2600|1069|9.62|6.68|8.49|16500|0.88|[shop](https://www.akkuteile.de/en/lithium-ionen-battery/size-18500/keeppower/keeppower-18500-with-2600mah-3-6v-3-7v-and-integrated-protection-electronics-p1850c4-1-piece_12112_3429)|
|2600|1069|9.62|6.68|10.6|18650|1.10|[shop](https://www.gbconline.it/it/prodotti/schedaprodotto?codice=37.2400.30-18650-2600-Li-ion-18650-3.6v-2,6ah-con-circuito-di-protezione-polo-consumer-xtar)|
|3000|1233|11.1|7.71|8.2|18650|0.74|[shop](https://www.technomediashop.it/pile-e-batterie/176-elemento-litio-3-7-18650-sky-ray-3ah-con-protezione-elettronica.html)|
|3200|1316|11.84|8.22|14.9|18650|1.26|[shop](https://www.technomediashop.it/pile-e-batterie/219-elemento-litio-keeppower-18650-3200mah-3-7v-con-protezione-elettronica-integrata.html?gQT=0)|

Note:
* La stima della durata della batteria con un motore treno viene da https://www.philohome.com/ttrain/ttrain.htm
* il modello 18500 entra dentro il cityhub 88009 e ha circuito di protezione
* comunque consigliabile aggiungere un fusibile ripristinabile PPTC per proteggere la batteria: MC33151 - 16 VDC, 3 A, 5.1 A, 2 s, Rettangolare [Farnell](https://it.farnell.com/multicomp-pro/mc33151/fusibile-ptc-reset-radiale-16v/dp/1800706) - [Datasheet](https://www.farnell.com/datasheets/4592201.pdf) "It reliably holds 3A under normal conditions and trips at 5.1A within approximately 2 seconds, then reset automatically once the fault clears."




## Moduli ricarica e Step-up (DC/DC boost)

| Descrizione | Carica | Scarica | Note | Link|
|-------------|-----|---|---|---|
| USB-C, ricarica LiPo 1S e boost | 1A | | non ha controllo ingresso, usare alimentatore max 1A | [shop](https://it.aliexpress.com/item/1005005656423941.html) |
| USB-C/micro, ricarica LiPo 1S e boost | 1A | 2A | non ha controllo ingresso, usare alimentatore max 1A| [shop](https://it.aliexpress.com/item/1005006859718795.html)|


