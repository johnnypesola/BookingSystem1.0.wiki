
# Iterationsplan vecka 15

### Analys av föregående iteration
Konfigurering av server har gått bra. Databasmoddeleringen har gått bra, men det är ännu inte klart om denna kommer att fungera med verkligheten. Därför bör tid finnas reserverad för eventuella ändringar genom större delen av utvecklingsprocessen.  
   
Undersökning av teknik för backenden var något som missades i föregående iterationsplan och räknades in i slutskedet. Något första version av gränssnittet har ej hunnits tagits fram för kund utan får skjutas upp till denna iteration. 

### Tidsrapport

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
| Redigera databas | Eventuella ändringar |Ej klart|2|1|
| Skapa första version av gränssnitt | |Klart|8|8|
| Vidareutveckla kravspecifikation | |Ej klart|6||
| Undersökning av teknik | |Ej Klart|6|8||
| Utveckla Backend | Gör första version av backend |Klart|10|4||
| Utveckla Frontend | Gör första version av frontend |Klart|0|3||
| Testning | Gör testning av backend |Ej Klart|8|0||
| Testning | Gör testning av frontend |Ej Klart|0|2||
| | |Summa|40|26|
| | |Tid sedan föregående iteration| |26|
| | |Tid totalt i projektet| |52|

### Mål
Syftet med denna iteration är utveckla en fungerande backend i ASP.NET (WebAPI) som kommunicerar med databasen och gör det möjligt för en framtida javascript klient att kommunicera med denna backend genom en REST-api.  
  
En slutgiltig kravspecifikation ska också sammanställas. Samt ett första gränssnitt ska produceras som ska visas för kund.