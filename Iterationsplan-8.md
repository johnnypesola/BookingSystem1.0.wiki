
# Iterationsplan vecka 22

### Analys av föregående iteration
Med tanke på målet för den föregående iterationen så uppfylldes den. Det går att skapa bokningstillfällen och lokalbokningar. Även buggfixar implementerades som upptäcktes i de manuella testerna. Dock finns det några kvar att åtgärda. En del kod skrevs om vilket ledde till att de tidigare skrivna testerna fick skrivas om något för att gå igenom och ingen tid blev över till att skriva nya tester.

Lite mer jobb än tänkt gick åt databasen och .net backend:en med en del omstrukturering.

### Tidsrapport

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
| Vidareutveckla kravspecifikation | |Ej klart|1|0|
| Undersökning av teknik | |Ej klart|2|0|
| Testning Frontend | Komplettera med tester för kontrollrar & directives |Ej Klart|8|2|
| Fixa buggar i Frontend | Upptäcka under manuell testning |Klart|3|2|
| Fixa buggar i Backend | Upptäcka under manuell testning |Klart|3|2|
| Utveckla Frontend | CRUD: bokningstillfällen |Klart|4|3|
| Utveckla Frontend | CRUD: lokalbokningar |Klart|4|6|
| Testning Backend| Manuell testning av hela backend |Ej Klart|1|1|
| Testning Frontend| Manuell testning av hela frontend |Ej Klart|3|3|
| Design Frontend | Omdesign av menyer |Klart|0|2|
| Utveckling Frontend| Ny huvudmeny |Ej Klart|0|4|
| Utveckling Frontend & Backend | Sökfunktion |Klart|0|3|
| Utveckling Frontend & Backend | Startsidan |Klart|0|3|
| Testning | Dokumentation av testning |Ej Klart|1|0|
| | |Summa|30|31|
| | |Tid sedan föregående iteration| |203|
| | |Tid totalt i projektet| |234|

### Mål
I denna iteration är målet att få alla funktioner att fungera bra. CRUD för lokalbokningar färdigställs och alla hittills upptäckta buggar fixas. När applikationen fungerar bra behövs det skrivas fler tester.