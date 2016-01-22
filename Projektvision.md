### Bakgrund och problembeskrivning
Västanfors Västervåla församling behöver ett bokningssystem för att planera sin verksamhet för lokalbokning. Idag så används ett flertal olika system blandat, allt ifrån bokningspärmar till befintliga undermåliga bokningssystem. Ett gemensam bokningssystem behövs för konferensbokning av lokaler, kyrkor vid förrättningar, samtalsrum, resurser som präster och vaktmästare.  
  
### Problem systemet skall lösa  
Det stora problemet är bokningspärmarna som används idag. Detta gör det väldigt jobbigt att ta reda på information om bokningar och gör det omständigt att boka en lokal och resurser såsom vaktmästare, präster, projektorer och liknande utrustning eller personer som ska kopplas med bokningen. 
Även matrelaterade bokningar ska ingå i systemet.

### Användar/mål-grupper
Målgrupperna är många, då bokningssystemet är tänkt att vara det centrala navet för all sorts lokalbokningar och statistik. Personal som är tänkt att använda bokningssystemet inkluderar; Administrativ personal för församlingen, Präster, Musiker, Vaktmästare, Pedagoger, Jurister, personal ansvariga för uthyrning av lokaler och kökspersonal.

### Marknad
Marknaden för ett webbaserat "one page" bokningssystem med styrkan ifrån dagens javascript bibliotek med mat och resursbokning är stor då de potentiella kunderna är många. 

### Beskriv konkurrerande och liknande system
Idag så finns det en en annan produkt på marknaden vid namn Aveny ifrån företaget Eniac. Produkten har några brister och saknar lokalbokningsfunktionalitet som inte gör det aktuellt som ett realistiskt alternativ för församlingen. Gränssnittet i Aveny upplevs inte som användarvänligt eller lättanvänt.

### Baskrav/Egenskaper/Features/Unique Selling Points
Applikationen kommer att ha ett väldigt flytande och lätt arbetat gränssnitt eftersom sidan som applikationen körs på i princip aldrig kommer att laddas om. Användargränssnittet kommer att ligga i fokus. Systemet kommer att vara lättarbetat oberoende för vilken målgrupp som använder systemet.
   
Systemet kommer förenkla hanteringen av bokningar avsevärt i jämförelse med de olika digitala och analoga system som används i dagsläget.

### Teknik
Teknologier som är tänkt att användas för systemet är en backend skriven i ASP.NET MVC vilket står för kommunikationen med en ms sql databas. Även validering av data kommer att ske i ASP.NET.  
I största del kommer ett javascript ramverk; Angular.js användas för att bygga applikationen, som sedan skickar och hämtar data till databasen med hjälp av ASP.net backend:en.
Största utvecklingsfokus kommer att i Angular.js utvecklingen, samt databasen.   
Servern kommer att vara bestå av en windowsbaserad server med webbservermjukvaran IIS samt MS SQL Databas server mjukvara (express) installerad. 

___
_Johnny Pesola_  
_Student i utbildningen Webbprogrammerare (start år 2014)_  
_Linnéuniversitetet_  