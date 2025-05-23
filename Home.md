### Daniel og Zain logbog



**Mandag:**
I dag blev vi introduceret til opgaven, som går ud på at udvikle en smiley-feedbackkonsol ved hjælp af en ESP32-mikrocontroller. Vi har identificeret og samlet det nødvendige udstyr samt opsat vores arbejdsplads og softwaremiljø. Vi stødte dog på en del tekniske udfordringer, særligt med at få ESP32’en til at fungere korrekt. På trods af flere fejlforsøg lykkedes det os desværre ikke at få systemet til at virke inden dagens afslutning.

**Tirsdag:**
Vi begyndte dagen med fejlfinding og fandt frem til, at problemet skyldtes forkerte GPIO-porte, som var blevet angivet til vores knapper. Efter at have rettet portnumrene fungerede systemet som forventet.

Vi har herefter arbejdet videre og fået etableret Wi-Fi-forbindelsen til ESP32’en, hvilket forløb uden større problemer. Derudover har vi implementeret tidsstyring med NTP (Network Time Protocol), så anordningen løbende synkroniserer sit ur med korrekt tidszone.

Med disse elementer på plads er vi klar til at fortsætte med næste del af opgaven.

En ekstra udfordring opstod, da alle knapper pludselig holdt op med at virke – efter 30 minutters fejlsøgning viste det sig, at GND-ledningen var faldet ud, hvilket forårsagede fejlen. En simpel, men frustrerende fejl, som heldigvis blev løst hurtigt, da vi fandt den.

**Onsdag:**
I dag har vi implementeret deep sleep-funktionen på vores ESP32, så enheden automatisk går i strømbesparende tilstand efter inaktivitet. Dette er især vigtigt i forhold til batteridrift og lang levetid. Vi testede systemet med et eksternt 2000 mAh-batteri for at sikre, at alt stadig fungerede uden USB-strøm — og det gjorde det.

Inden vi gik hjem, sørgede vi for at oplade batteriet så meget som muligt for at teste, hvor længe systemet kunne køre på ren batteridrift til næste dag.

**Torsdag:**
Vi startede dagen med at tjekke batteritilstanden, og vi konstaterede desværre, at batteriet var helt afladet. Vi ved ikke præcist, hvor meget strøm der var tilbage i batteriet, da vi forlod det onsdag, men vi kunne ikke nå at lade det helt op, da vi havde begrænset tid. Det sidste batteriniveau var svært at vurdere, da indikatoren kun viste én prik.

Det indikerer, at systemet muligvis ikke kan holde strøm en hel dag i den nuværende konfiguration — i hvert fald ikke uden optimering. Vi vil derfor overveje forbedringer, f.eks. kortere opvågningstid, flere perioder i deep sleep, eller et større batteri, hvis enheden skal være fuldt bærbar over længere tid.

Vi har desuden tilsluttet batteriet (som var helt afladet) til en PC for at oplade det via USB. det har taget 3 timer og 30 min og få den op fuld opladning vi skal til at teste nu hvor lang tid batteriet nu holder nu til imorgen. 

Vi har nu også fået sat MQTT op og får sendt data til vores lærers server, så han kan følge med i de registrerede feedback-tryk og deres tidspunkter.

**Fredag**
Vi er mødt ind idag og batteri har stadig strøm det har kørt i lidt over 7 timer nu og køre stadig der er blevet trykket på knapperne under processen og vi vil forætte med at vente og se hvad der sker men det batteri vi har brugt er også blevet fuldt opladet til det meste

Vi har observeret, at når ESP32’en går i deep sleep, så begynder den gule LED nogle gange at blinke i et stykke tid og stopper derefter. Dette er ikke noget, vi selv har implementeret i koden. Vi har en mistanke om, at det kan skyldes, at batteriet var ved at løbe tør – for den dag, vi satte den til, blev den ved med at blinke, og da vi tog den med hjem senere, blinkede den kun kortvarigt og slukkede derefter helt.