**Mandag:**
I dag blev vi introduceret til opgaven, som går ud på at udvikle en smiley-feedbackkonsol ved hjælp af en ESP32-mikrocontroller. Vi har identificeret og samlet det nødvendige udstyr samt opsat vores arbejdsplads og softwaremiljø. Vi stødte dog på en del tekniske udfordringer, særligt med at få ESP32’en til at fungere korrekt. På trods af flere fejlforsøg lykkedes det os desværre ikke at få systemet til at virke inden dagens afslutning.

**Tirsdag:**

Vi begyndte dagen med fejlfinding og fandt frem til, at problemet skyldtes forkerte GPIO-porte, som var blevet angivet til vores knapper. Efter at have rettet portnumrene fungerede systemet som forventet.

Vi har herefter arbejdet videre og fået etableret Wi-Fi-forbindelsen til ESP32’en, hvilket forløb uden større problemer. Derudover har vi implementeret tidsstyring med NTP (Network Time Protocol), så anordningen løbende synkroniserer sit ur med korrekt tidszone.

Med disse elementer på plads er vi klar til at fortsætte med næste del af opgaven.

En ekstra udfordring opstod, da alle knapper pludselig holdt op med at virke – efter 30 minutters fejlsøgning viste det sig, at GND-ledningen var faldet ud, hvilket forårsagede fejlen. En simpel, men frustrerende fejl, som heldigvis blev løst hurtigt, da vi fandt den.