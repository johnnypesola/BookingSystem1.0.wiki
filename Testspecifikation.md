# Frontend: Angular.js 

### Testmiljö
För att testerna ska kunna upprepas måste [Node.js](https://nodejs.org/) installeras. Resten av verktygen (karma mm.) följer med i repositoriet som javascript bibliotek som körs i Node.js.
   
För testerna användes Webstorm som IDE (ej krav) och Karma som testverktyg med Karma pluginet html2js-preprocessor för att automatiskt generera html dokument som påvisar täckningsgrad av de skrivna enhetstesterna.   

Backend är inget krav då testerna simulerar tjänsterna som returnerar data från backend.   
   
Testerna i sig finns utspridda i samma mappar som javascript filerna som testades, med suffixet [dokumentnamn]_test.js

### Tillvägagångsätt
Starta kommandotolken i operativsystemet. Navigera sedan till Angular.js projektet. Skriv sedan "npm start" för att starta en lokal webbserver. Starta sedan upp en till kommandetolk, navigera till Angular projektet och skriv "npm test". Nu visas testernas utfall samt mappen "coverage" uppdateras med html dokument som påvisar täckningsgraden.
   
### Testfixturer
Testfixturer används för att simulera data som skickas ifrån backend. Dessa hittas [här](https://github.com/1dv430/jp222px-project/blob/master/BookingSystemFrontEnd/BookingSystem/karma_test_includes/TestHelper.js) som definierade JSON variabler.   

### Testresultat
Resultaten ifrån ovan beskriva tester hittas i [Testraporten](https://github.com/johnnypesola/BookingSystem1.0/wiki/Testrapport)

# Backend: .NET C# (Microsoft IIS & SQL Server) 

### Testmiljö
Testerna utfördes i Visual Studio 2013 med tilläggsprogrammet JetBrains DotCover 3.1.

### Tillvägagångsätt
Testerna för täckningsgrad utförds manuellt. Dotcover har en funktion som känner av vilken kod som exekveras vid användning av backenden. I och med detta kan Angular.js frontenden användas för testning av funktionalitet av backend och täckningsgrad, vilket valt att göras i detta projekt för att spara tid.

### Testresultat
Resultaten ifrån ovan beskriva tester hittas i [Testraporten](https://github.com/johnnypesola/BookingSystem1.0/wiki/Testrapport)