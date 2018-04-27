# Template
### Vad har jag gjort?

### Vad har jag lärt mig

### Vad ska jag göra nästa gång?
***

# 2018 - 04 - 27

### Vad har jag gjort?
Jag har flyttat titeln till layout sidan. Därmed kan jag ändra titeln via controller.rb så att den ändras beroende på vilken sida som laddas. 
Jag har ändrat mitt grid så att knapparna är på samma rad.
Jag började också använda keyframes till knapparna.
Mycket småfixar.
Redigerade utseendet.

### Vad har jag lärt mig
Att använda keyframe animations i css.

### Vad ska jag göra nästa gång?
Fixa skiten...
Bestäm hur sidan ska se ut.
Ändra så att sidan inte använder så mycket view -width och height, det blir kaos.

***

# 2018 - 04 - 20

### Vad har jag gjort?
Jag har skapat en ganska grundlig layout för hur hemsidan ska se ut. Jag skapade en aside med en ikon (som inte syns för tillfället). I framtiden ska man kunna gömma/visa asiden när man trycker på ikonen. Jag har skapat en titlebar där titeln ska stå. Nedanför titelbaren finns en content ruta där jag med hjälp av stasis ska kunna lägga in olika innehåll för de olika sidor. Jag har med hjälp av css lagt till transitions till länkarna i menubaren. Jag ändrade fonten på all text till roboto (fonten tog jag från googles font sida). Jag skapade första sidans content. Den innehåller en optionsknapp som skickar en alert när man trycker på den, en preliminär bild som ska föreställa spelet och en shuffleknapp som också skickar en alert när den aktiveras.

Edit 2: Jag försökte fixa gridet till nästa gång men lyckades bara ta bort sidebaren. Jag planerar på att bryta min sketch och flytta ikonen för sidebaren till vänstersidan av titlebar och helt gömma sidebaren när den inte är aktiv.

### Vad har jag lärt mig
Att man inte ska göra asiden som en del utav sidans grid. Den behöver stå fristående med en display: absolute; Så att den inte stör resten av innehållet på sidan. Just nu kommer jag behöva skriva om hela gridet pånsidan för att det ska fungera

### Vad ska jag göra nästa gång?
Ändra gridet på sidan så att asiden står själv och inte använder grid.

Edit 2: Finslipa gridet och lägg till sidebaren så att man kan navigera. Lägg till javascript för funktionen av knappen. Använd margin-left:25% för att flytta innehållet åt vänster och width: 25% för att flytta sidebaren.

***

# 2018 - 04 - 13

### Vad har jag gjort?
Jag har skapat en skiss över en hemsida där man ska kunna köra ett spel. Det kommer finnas en sidomeny, som öppnas om man trycker på en liten ikon uppe till vänster på sidan, där man kan välja tre olika hemsidor: How to play, Stuff, About. Dessa kommer leda till nya sidor med nytt innehåll där layouten för hemsidan är samma men istället för att spela spelet kommer text upp som berättar: Hur man spelar/lite random saker/Om hemsidan. På förstasidan kommer spelet finnas. Där kommer även en options knapp finnas där man ska kunna välja bild samt ändra storleken på spelplanen. Spelet kommer använda sig av en bild som är uppdelad i flera rutor som är kopplade till olika delar i en sprite sheet.

På en smartphone kommer optionsknappen finnas i sidomenyn istället för på startskärmen eftersom detta tar mindre plats. Sidomeny knappen kommer istället finnas på den högra sida (Jag kanske ändrar detta senare).

### Vad har jag lärt mig
Jag har lärt mig att planera upp på papper hur min hemsida ska fungera innan jag börjar arbeta med koden för hemsidan.

### Vad ska jag göra nästa gång?
Nästa gång ska jag börja arbeta på hemsidans layout.
Om jag hinner så vill jag också lägga till Stasis på sidan, så att jag enklare kan lägga till och arbeta med innehållet på de olika sidorna.