# Template
### Vad har jag gjort?

### Vad har jag lärt mig

### Vad ska jag göra nästa gång?

***

# 2018 - 05 - 19
### Vad har jag gjort?
La till lite underhållning på startsidan (la till en canvas och javascript till startsidan). 
Justerade template css och mediaquerys för att fungera med landscapemode på telefonen. 
Tog bort gridet från .all för att kunna använda canvas.
La till en extra knapp i overlay.
Skalade om massa bilder i fotoshop för att de skulle passa till random stuff sidan.
Skapade stuff sidan.
La in alla bilder som var till stuff sidan i ett sprite sheet.
Ändrade sökväg på alla bilder.
Delade upp bilderna i desktop och mobile mappar.
Valde de nya mobilanpassade bilderna till mobil vyn. (Iphone 6s)

### Vad har jag lärt mig
Jag har lärt mig använda spritesheets och sätta kordinaterna för bakgrundsbilderna. 
Jag har tränat mig på att justera bilder så att de passar ett visst format.
Jag har tränat mig på att justera layouten för olika objekt.
Jag har tränat mig på att använda mediaquerys för telefonen.

### Vad ska jag göra nästa gång?
Optionellt: Ändra options knappen på startsidan med keyframes så att den expanderar och visar en ny options meny.
Klar

***
# 2018 - 05 - 18
### Vad har jag gjort?
Mobilanpassade sidan. La till mediaquerys som styr för om sidan öppnats på mobilen. La till nya klasser för about och how_to_play page. Ändrade toggleCreatorText() så att den tar ett argument.

### Vad har jag lärt mig

### Vad ska jag göra nästa gång?
Lägg in alla bilder i ett sprite sheet
Lägg till bilder för telefonen i sprite sheet
Lägg in random bilder i ett spritesheet, dela upp dem i stuff hemsidan som exempel bilder.

***
# 2018 - 05 - 07
### Vad har jag gjort?
Flyttade about sidans css till en template page css fil. Därmed kan jag använda about sidans layout som template för alla sidor och skriva över det om det behövs.
Korrigerade paddingen på paragraferna i template.
Ändrade titel, mininote och text som passar till How to play sidan.
Små justeringar i template.

### Vad har jag lärt mig

### Vad ska jag göra nästa gång?
Ändra mininote imagen till något mer passande.
Lägga in alla bilder i en gemensam fil och göra den till ett spritesheet.
Fråga David, Daniel vad som behöver förbättras...


***

# 2018 - 05 - 05
### Vad har jag gjort?
Gjorde headerns position till fixed.
Ändrade till % istället för vw, vh. Hemsidan betedde sig konstigt med vw, vh.
La till innehållet i about (Titel och några paragrafer).
Justerade storlekarna på body och .all divs.
flyttade bordern på .about_game till .creator.
La till en bakgrundsbild till about sidan.

### Vad har jag lärt mig
Att % kan vara bättre i vissa tillfällen.
Att använda smartfilters i photoshop.

### Vad ska jag göra nästa gång?
Ändra designen på how to play till något liknande about sidan.
Lägga in alla bilder i en gemensam fil och göra den till ett spritesheet.

***

# 2018 - 05 - 04
### Vad har jag gjort?
Bytte från opacity till rgba på overlayen för att testa om problemet med transition kvarstod. 
Både rgba och opacity har problem med transition. Den hoppar över transition när den går från visibility: hidden, till visibility: visible.

La till en how to play sida. 
Photoshopade en bild till how to play sidan.
La till startsidan i sidebaren.
Fixade problem med img som fastnade i botten av sidan.
La till about sidan. 
Photoshopade bild för skaparen av sidan.
Skapade informations panelen för skaparen.
La till en "Show more..." text för att expandera texten för skaparen.
La till javascript för att expandera texten.
Fixade layouten för about page.
Style:ade about page.

### Vad har jag lärt mig
Inget nytt

### Vad ska jag göra nästa gång?
Jag ska göra klart about sidan. (Lägga till en rubrik, brödtext om spelet. Alt bild)

***

# 2018 - 05 - 03
### Vad har jag gjort?
La till javascript.
Ändrade namnet på sidebarens klasser till sidebar_*.
La till Boxshadow på knapparna.
Ändrat alla units på sidan så att den ska fungera bättre när man zoomar in/ut.
Skapade en kopia av projektet och tog bort all css för att börja om på nytt.
Tog bort grid columns på .all eftersom jag inte kunde göra headern till 100vw utan att hela griddet följde med.
Ändrade namnet på css klassen .show_sidebar till .show så att den kan användas generellt.
La till toggle function för sidebaren.
Justerade positionen av sidebaren.
La till en icon med toggle funktionen i headern.
Ändrade font-family och la till lite borders.
Färdigställde layouten för hemsidan.

Tänker ändra designen på innehållet till att 
ha tre knappar i mitten av skärmen som täcker spelet/main_content, 
Options Play/Continue Reset/shuffle.
Dessa knappar ligger på en div som har 
svart bakgrundsfärg med en låg alpha 
så att man ser igenom den.

Flyttade de tre knapparna till ett overlay som täcker det andra innehållet.
Lyckades placera dem efter timmar av jobb. Hatar css och html.
Skapade en toggleOverlay() funktion;
Hittade Bug: När man aktiverar overlay animationen så 
kan den ibland fastna utan opacity och efter transition tiden hoppa fram utan en animation.
La till toggleOverlay() på Play knappen.

### Vad har jag lärt mig
Att ingeting fungerar som det ska när man jobbar i css.
Att positionera objekt.
Att optimera hemsidan efter olika storlekar.
Att undvika vw, vh.

### Vad ska jag göra nästa gång?
Skapa en utav de 2-3 resterande sidorna.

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