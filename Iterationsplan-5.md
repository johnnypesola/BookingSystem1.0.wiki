
# Iterationsplan vecka 19

### Analys av föregående iteration
Stötte på problem vid Testning av frontend: Simulering av service som levererar data asyncront ifrån backend. Tog tid att förstå och lösa men fungerar nu bra. CRUD funktionalitet är skapad och fungerar för objekt i både front- och backend. Förändingar i backend för att att leverera korrekta felmeddelandet ifrån databas till frontend. Lokal CRUD funktionalitet är ej helt klar ännu. Ajax-laddnings indikator vid seg laddning från server samt design av fel-, varnings- och lyckades-meddelanden i frontend.
   
Enhetstester för backend skrivna. Tog väldigt lång tid och är ej realistiskt. Testningen tar för lång tid. Något måste testas mindre. [Ny testdokumentation hittas här](https://github.com/1dv430/jp222px-project/wiki/Testrapport)

### Tidsrapport

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
| Vidareutveckla kravspecifikation | |Ej klart|1|0|
| Undersökning av teknik | |Ej klart|2|5|
| Utveckla Backend | CRUD: lokaler |Klart|5|1|
| Utveckla Frontend | CRUD: lokaler |Klart|10|16|
| Utveckla Backend | CRUD: resurser |Ej Klart|2|0|
| Utveckla Frontend | CRUD: resurser |Ej Klart|2|0|
| Utveckla Frontend | Google maps lokaler |Klart|2|7|
| Testning | Gör testning av backend |Ej Klart|1|0|
| Testning | Gör testning av frontend |Ej Klart|3|0|
| Testning | Dokumentation av testning |Ej Klart|1|1|
| | |Summa|29|30|
| | |Tid sedan föregående iteration| |114|
| | |Tid totalt i projektet| |144|

### Mål
Syftet med denna iteration blir vidareutveckling av CRUD funktionalitet. Mycket struktur är klart vilket gör CRUD- och testkod mer lättskapad. CRUD funktionaliteten slutförs på lokaler med implementation av google maps för GPS inmatning av GPS kordinater. Samt bilduppladning för bilder på lokaler. Därefter skrivs tester för detta. Därefter CRUD funktionalitet på Resurser om tid finns till.