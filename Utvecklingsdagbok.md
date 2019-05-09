## 9/5 - 2019

### Idag
 Idag fixade jag dokumentation till allting

## 2/5 - 2019

### Idag

Idag fixade jag så att man kan lägga in bilder på sin post och så att man kan redigera sin post

### Problem

Ett problem var hur jag skulle få in bilderna i posten utan att de blev över hela sidan och hur stora som helst. Jag begränsade därför till 200*200px i slim. Jag hoppas för övrigt att en img blir escapead automatiskt så att man inte kan hacka sidan den vägen. 

### Nästa

Nästa gång ska jag vara klar

## 25/4 - 2019

### Idag

Idag fixade jag klart så att man kan visa en specifik post och jag är klar eller nästan klar med kommentarssystemet
Jag la även till lite säkerhet genom att kolla om sessionen var inloggad på lite fler ställen.

### Problem

Ett problem jag hade var hur jag skulle begränsa så att man bara kunde ta bort sina egna kommentarer och inte andras. Jag löste detta genom att skriva ett villkor i slim-filen som gjorde att delete-knappen enbart visas när comment["user_id"] == session[:user_id]. 

### Nästa

Nästa gång ska jag fundera ut hur man kan nesta kommentarerna under varandra, jag är fortfarande inte helt säker på hur jag ska göra det. Jag ska kanske också fixa upvotes på kommentarerna. Har jag tid ska jag fundera på om man ska kunna sortera efter upvote-count och inte bara efter nyast så som jag har det nu. 
 
## 11/4 - 2019

### Idag

Idag fixade jag klart upvotessystemet, jag la grunden för att visa en specifik post. 

Här är sekvensdiagram på upvote-systemet:

![](https://i.imgur.com/xHF89Rk.png)


### Problem

Ett problem var hur jag skulle lösa så att man kan ta bort sin upvote och ändra till en downvote och så. Jag löste detta genom att lägga till en parameter i min upvote-funktion. Jag fixa det genom att den nu kollar den vilket värde ens upvote hade innan och anpassar vilket värde den stoppar in. Exempel om man har upvoteat och vill downvotea så ligger ens värde på 1 innan. Då stoppar man in -2 vilket slutar på -1, pga 1 = upvote -1 = downvote 

### Nästa

Nästa gång ska jag fixa klart så man kan visa bara en post och så ska jag börja med kommentarerna. Jag ska fundera ut hur man kan nesta kommentarerna under varandra. 

## 4/4 - 2019

### Idag

Idag fixade jag klart inloggningssystemet, jag la grunden för att skriva posts och jag började även med upvote-systemet. J

### Problem

Ett problem var hur jag skulle lösa så att den räknade rätt i antalet upvotes. Jag har inte helt fått det att fungera rätt nu men jag har fått funktionen jag har skrivit att summera upvotes i alla fall, så nästa gång ska jag bara få den att lägga in den siffran i databasen. 

### Nästa

Nästa gång ska jag fixa klart upvote-systemet och kanske fundera på CSS och lite sånt. Har jag tid över kan jag fundera på kommentarer.


## 28/3 - 2019

### Idag

Idag började jag på databasstukturen och mappstrukturen och gjorde klart mitt mitt ER-diagram


![](https://i.imgur.com/VTEJHTf.png)

### Problem

Ett problem var hur jag skulle lösa så att man bara kan upvotea en gång per grej. Min lösning var att ha en relationstabell med post_id och user_id som man kan kolla igenom innan man tillåter en upvote eller downvote. Som optimering så tänker jag dock inte räkna alla upvotes varje gång utan jag sparar summan som ett värde i posten som man ändrar vid upvoten. 

### Nästa

Nästa gång ska jag fixa klart inloggningssystemet och fundera på posts och hemsidans layout och sånt. 



## 21/3 - 2019

### Idag

Idag skrev jag på projektplanen och påbörjade mitt ER-diagram

### Problem

Inga

### Nästa

Nästa gång ska jag påbörja arkitekturen och kanske funktionaliteten. 

