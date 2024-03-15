# Analyseren 🧠

## 4 Maart
### Briefing/debrief

# Ontwerpen ✏️

## 8 Maart

### UML diagram en Wireframe

Op deze dag heb ik na de code review een nieuw wireframe en UML-Diagram getekend. In het wireframe heb ik ik getekend wat er gebeurd als er op bepaalde dingen worden geklikt en de daarbij horende routes neergezet. Hetzelfde heb ik in een klein UML Diagram neergezet. 

De schetsen van de site zelf heb ik nog niet gemaakt omdat ik graag het design uit semester 1 werkend wil krijgen. Mochten er toch nog dingen worden veranderd zet ik het in deze wiki neer. Hieronder heb ik 2 plaatjes van de tekeningen neergezet:

![IMG_4551](https://github.com/DamianR2004/server-side-rendering-server-side-website/assets/144007686/9d3cdcfd-bda4-4fba-b48e-db4726069adf)

![IMG_4550](https://github.com/DamianR2004/server-side-rendering-server-side-website/assets/144007686/8c46523f-5524-4d05-ad8a-5261252fb94c)





# Bouwen 🔨







## 13 Maart

Op deze dag heb ik de laatste puntjes op de i gezet. Ik heb uiteindelijk alle pagina's weten te verbinden en alle data is ingeladen. Er was nog wel een probleem met de directus database. Want als er 1 huis in verschillende lijsten moest worden geplaatst was dat niet mogelijk. 

Nadat de database voor de lijsten opnieuw was aangemaakt was dit wel mogelijk. Ik heb hiervoor wel een fields link en mijn EJS namen voor moeten aanpassen. Hieronder heb ik 2 stukjes code neergezet die zijn aangepast:

1. https://github.com/DamianR2004/server-side-rendering-server-side-website/blob/75dd36e891d91996dad0567c6268cc38dcd1230f/server.js#L43-L48


2. https://github.com/DamianR2004/server-side-rendering-server-side-website/blob/75dd36e891d91996dad0567c6268cc38dcd1230f/views/lijst.ejs#L3-L17

# Integreren ⚙️

## 14 Maart
### Site online zetten met Cyclic

Op deze dag heb ik de laatste versie voor deze sprint gepushed met GitHub en daarna online gezet met cyclic.sh waar deze link uitkwam:

https://tiny-pink-boa-wrap.cyclic.app




# Testen 👀

## 14 Maart

### Lighthouse test

Ten slotte heb ik ook nog 1 test laten uitvoeren namelijk: Lighthouse. 
Hier heb ik weer informatie gekregen over hoe ik mijn site iets toegankelijker kan maken. Toen ik mijn site door de lighthouse test had gehaald kwam hier een score van 91 uit.

Er waren nog 2 dingen die ik kon aanpassen om een betere score te krijgen namelijk:

1. Aria labels toevoegen aan links
2. De pagina bevat een kop, link voor overslaan of herkenningspuntregio

De tweede had ik nog niet eerder gezien maar dit komt waarschijnlijk door het gebruik van EJS in combinatie met een include. In de volgende sprint probeer ik dit op te lossen.

Hieronder heb ik een foto van deze test ingevoegd:


<img width="500" alt="Scherm­afbeelding 2024-03-14 om 12 37 37" src="https://github.com/DamianR2004/server-side-rendering-server-side-website/assets/144007686/06f84392-856a-44c5-8c91-c3a28fa4b51b">



### Sprintreview Funda

Ook hadden we op deze dag nog een sprintreview van de opdrachtgever. Hierin kon iedereen zijn werk laten zien en kregen we feedback op het huidige product. Zelf kreeg ik op 3 verschillende punten feedback namelijk:

1. Maak 1 pagina in orde voordat je aan de volgende gaat beginnen

Omdat ik eerst alle data wilde inladen voor de 3 verschillende pagina's had ik minder tijd voor de styling. Mij werd aangeraden om het per pagina aan te pakken. Dus eerst 1 pagina inladen en dan meteen gaan stylen. 


2. Maak gebruik van breadcrumbs 

Ook raadden ze aan om breadcrumbs te gebruiken. Hiermee is goed te zien op welke pagina je zit en hoe je terugkan naar een andere pagina.

3. Let op font gaps

Wederom een puntje voor de styling. Ik kan dit aanpassen door margins en paddings aan te passen.


Ook ga ik nog even de code naar de opdrachtgever sturen zodat ik daar nog wat extra feedback op kan krijgen.
 

## 15 Maart

### TEST read.me


Op deze dag heb ik nog mijn read.me laten testen door Lisa. In de readme had ik beschreven hoe het project in elkaar zit, welke code ervoor is gebruikt en hoe je het kan installeren. Over het algemeen was de readme duidelijk alleen kon ik nog wat meer comments in mijn code neerzetten, hiermee is het ook duidelijk voor andere mensen die de code willen gebruiken/lezen. 

