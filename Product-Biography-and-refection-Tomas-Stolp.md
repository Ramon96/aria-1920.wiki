## Table of contents

## Process

#### Week 1
## Briefing and debriefing
We started of with the Kick-off of the project with Joost, Vasilis and of course my partner in crime Ramon.
We thought initially that we had a general kick-off with everyone and then in the afternoon room for a meeting with the project-leader, Joost. That's why we had a meeting arranged at 13:00. But this wasn't the case. But it didn't really matter, this way we had some time to prepare and then we did the meeting anyway.

During the briefing everything went quite fast. Joost immediately began telling about the Aria project and about all the stakeholders / organisations and people that are involved in the bigger picture. This helped us immediately with scoping the project actually. Because for instance, it became clear that we’re not here to build a recommendation engine with heavy algorithms and stuff. Joost told us, if we were interested in stuff like that besides the Meesterproef, we can are welcome to get involved and look into the project from different areas / expertises with other people that are involved.

Anyway, further development and additional features are infinitely expandable. Good to know, but the more important to know what Joost expects us to do and what we expect we can do for him and us in 5 weeks.

After the meeting Ramon and I wrote a debriefing based on the briefing in relation to the case description. We noticed (which is not really surprising ) that the case description and the way we interpreted it became more clear during the meeting. You can ask stuff if you’re in a conversation with someone else and reach deeper insights than when you’re just reading the case description.

## Meeting the day after
We promised to meet up again with Joost at the end of the day to look at the debriefing together. This way we had time during the day to research where possible challenges may arise. Based on those findings we adjusted the debriefing a bit and talked with Joost.

I learned that it is important to also write down things that are outside the scope of our project. But then again, there’s a ton of things we won’t be able to do within the 5 weeks. So we made a small list of things we know we’re definitely can’t do. Not to be rude, but to protect us and general expectations.

## Spotify oAuth
Besides that I immediately dove into the Spotify oAuth process that we need to implement to be able to use certain Spotify services. I first started of with a basic example Spotify provides themselves and later on I tweaked it and implemented it to fit our needs. I get it, and I tried to visualise it with sketches to better understand it myself. But it’s still a little magical since you don’t really know what happens on their side. But I understand the basic flow. ( and later on it got more and more familiar).

## Spotify API
With the Spotify API we can retrieve all sorts of user specific data and tracks, artists and additional data as well. You could say it’s build up in authorisation scopes. For a Spotify user to be able to request certain data, you need to give Spotify permission with a certain scope that overhauls that data. 

Let me explain it like this, for me to only retrieve my account data like username, mail, etc. I need a scope of ```user-read-private```. This then means I can retrieve (read-only) data which contains subscription information. But I can’t just get the last 100 liked songs of my account, I need to add another scope for that. 

We use the following scopes: 

* ```User-read-private (subscription info)```
* ```User-read-email```
* ```Streaming```
* ```User-library-read```
* ```User-read-playback-state (for getting the playback-state)```
* ```User-modify-playback-state (playing songs for instance)```

More on authorisation scopes can be found over here: https://developer.spotify.com/documentation/general/guides/scopes/#user-top-read

## Spotify SDK (beta)

Setting things up 
Experimenting with events and the list-items
Basic list was there, we can retrieve data 




#### Week 2
## Started off with meeting Joost (dinsdag?)
Meeting Vasilis, ging goed, maar visueel even een slag slaan voor gesprek Joost 
Hebben we gedaan, we installed font-awesome for vue to have easy and consistent acces to a large set of icons. Especially brand icons like Spotify. 
Ramon did some quality control over the styling of elements. Made color function which can be globally used, super cool while I was refactoring the HBS templates and styling minor things in between before we met Joost again.

## Feedback Code & design reviews
When I met up with Joost and others, I found out others were still really busy with concepting and setting things up. That’s not good or bad, we have very different cases. But we already had a solid code base up and running, live environment and busy with prototyping something. 

Spotify API logic, persisting the token in the url and then hackily get it again from the URL to use it for the API and the SDK, waiting for the SDK playtrack to be ready etc. was pretty heavy. Maybe I wanted to explore it too fast. Code became a little messy quickly.

The problem was that very quickly the codebase became a little hard to follow. Things worked out fine, but this was only the beginning and we had a lot of API calls and different sources of data ahead of us. It would come to a point where it’s hard to organise communication, states, dynamic data and keeping that all on track together.

We need to do something about it now and look ahead of how we’re gonna manage all those different things. Also the SDK requires a lot of client-side interactivity, which is nice, we want that to cover a greater, more app-like and Spotify like experience, but with more to come, we better find a solid solution to keep a better overview.

So with these challenges I went to Joost. Joost was clear, if our codebase is so huge and if you need a SPA experience but still a lot of flexibility, better accessibility options than regular SPA’s and better maintainability and code splitting, we could experiment with Nuxt or Next. It was up to us if we went for it or not. But we felt eager to get to know more about it. And after some research, we thought, we can be scared off, we can avoid it because we things it’s too advanced, but we can also full-on dive into it and get to learn some new stuff. Because you have to rise and fall and get back up again to be able to learn something. And we like a challenge, we like to learn. And although somethings went a little over our heads at first and we still don’t got it fully covered, a lot of things start to make sense along the way and even afterwards. You could say afterwards is too late, but better now than never and I have to say, it was a rollercoaster, but we got pretty damn far and I’m really proud of what I learned and what we learned all together.

So we went for Nuxt. So the last two days of the week we rearranged everything and got Nuxt setup. That was hard. Very hard at first. It was totally different, different architecture, opinionated, a state manager came into play, serverMiddleware came into play, SSR and CS operations blew our minds again although we thought we had it covered by now. Nuxt does magical things and it took a long time to get a good understanding of deeper concepts Nuxt covers. Even thought we did tutorials, we read documentation, Nuxt docs, Vue docs, etc. etc. Still the automatic code splitting and what is handled where was quite unnatural at first.

## Pair programming
Ramon got feedback from Joost that we should try out pair-programming. We were already calling all day long as if we sat across the table. And we found out stuff together sometimes. But actual pair programming (and then remote) was something we could learn a lot from. So from then on we did that a lot. A lot of pair programming with heavy complex things and strategic approaches, and then sometimes working apart while calling and then do stand-ups, evaluations, update issues etc. to get up to date of each other’s findings and progess. This way we learned a lot from each other. Even more than we already did.

When we pair program, someone would watch along on the other’s screen or even take it over often with Teamviewer. We would explore topics, challenges and solutions together and it was very nice because if I was looking along with Ramon and we need to figure something out, I switched to my laptop and searched along with him or explored another issue ahead so we could come together and save time and learn together. 


#### Week 3
### What I did
Getting along better with Nuxt
### How that went
### Feedback
#### Design review
#### Code review

#### Week 4
### What I did
### How that went
### Feedback

### Next level pair programming 


#### Design review
#### Code review

#### Week 5 Ending sprint
### What I did
### How that went
### Feedback


## Woensdag 20 mei
Woensdag ben ik aan de slag gegaan met de
## Donderdag 21 mei

## Vrijdag 22 mei

## Maandag 25 mei
Verder gegaan aan de app, coaching gesprek gehad met Vasilis, die gaf ons de tip om nog een goed blik verf open te trekken voordat we met Joost in gesprek gingen. Dat hebben we gedaan. Echter hebben wij Joost die dag niet gesproken omdat Joost even niet in de buurt was. Dit hebben we de dag daarna opgepakt en toen was hij blij verrast met wat we allemaal al hadden.

## Dinsdag 26 mei

## Woensdag 27 mei
Feedback Code review
Blijf progressive enhancement, accesability in gedachten houden (wat wij wel doen, maar wat een uitdaging begint te worden met een halve SPA). We kunnen experimenteren met Vue.js en Nuxt.js om te kijken of we en isomorphic / univeral app kunnen maken. De voordelen daarvan zijn: performance boost en meer controle want veel elementen / views worden SSR, daardoor ook meer accesability out of the box en meer kans om het zelf meer toegankelijk te maken, en SEO is een bonus omdat pagina's nu ook echt geïndexeerd kunnen worden. Het grootste pluspunt is dat we stijl en interactiviteit en de states daarvan kunnen scopen binnen componenten wat op de lange termijn veel meer overzicht biedt. Hierdoor wordt het meer behapbaar, kunnen we het beter onderhouden en kunnen we er beter op voortborduren.

## Donderdag 28
Feedback Design review
Grouping, kleur, kleurpallet, transparantie, (nabijheid is juist het probleem), dus 



## Vrijdag 12 juni
Vandaag ben ik aan de slag gegaan met het analyseren van kleuren in een afbeelding. Ik had een tijd geleden zelf een klein experiment gedaan waarbij ik de prominente kleur middels een package uit de afbeelding data kon halen.

Dit gebeurde server-side. Want je moet de afbeelding kunnen uitlezen. Tot ik erachter kwam dat het ook eventueel mogelijkheden zijn via de client.

Ik dacht, wanneer is het nodig om de albumcover kleur te weten? Op het moment dat er een huidig gespeeld nummer is en op het moment dat deze wordt geüpdate. Dan zouden we de albumcover kleur kunnen berekenen.

Wanneer en hoe updaten we de data? Middels een interval die eens in de zoveel tijd een call doet naar onze API, die doet een call naar Redis en naar de spotify/now-playing endpoint en de response met hetzelfde nummer met progress of een nieuw nummer wordt teruggestuurd.

Maar als we continu een nieuwe request en een response hebben, willen we niet elke keer ook nog: 
1. Afbeelding request doen en readstream naar writestream
2. Afbeelding uitlezen
3. Analyse
4. Swatches filteren
5. Prominente kleur terug sturen

dit doen we liever alleen op het moment dat het nummer wijzigt.

We hebben overwogen om te kijken of we niet de Redis cache kunnen terug sturen als het nummer nog hetzelfde nummer is, maar dat kan weer problemen veroorzaken bij het ophalen van de status, de progressie in milliseconden etc.

Wat is dan de oplossing? Altijd de nieuwe data terugsturen? 





## Feedback laatste week Joost en de reviews
### Joost
* Search laat wat meer zien, in elk geval waar je bent
* Haal schermpjes met verbinden weg, wil rechstreeks naar search toe gaan
* Marges en dergelijke stijl rechttrekken en fine-tunen, XD bestand krijgen we nog voor de details
* 
### Koop design review
* Duidelijk maken waar de gebruiker is in een verhaal
* Misschien eerst naar de detail-pagina en vervolgens de keuze geven om af te spelen of niet (maar dat doen we nu bewust niet, omdat het 1. op Spotify moet lijken en het dat nu doet, Joost daar juist tevreden mee is en nog belangrijker: omdat het qua UX een klik scheelt, het juist de bedoeling is dat je iets kunt aanzetten zonder gelijk naar een detailpagina te gaan (om casual door te kunnen browsen) en pas naar de detailpagina te gaan op het moment dat je meer informatie wilt weten / tevreden bent / geïnteresseerd bent in het nummer of vanuit daar verder te kunnen browsen.
* Aangeven wat je kunt doen op een pagina

### Janno
Ik zat met een aantal vragen, maar de meest brandende ging over de manier waarop we Spotify continu "callen" om de data die omgaat in onze app een soort van real-time up-to-date te houden.

Het voelt niet zo clean om bij voorbaat een call te doen en vervolgens om de zoveel seconden die state bij te werken. Maar bepaalde voorbeelden en Spotify zelf geven weer aan dat met misschien wel de way to go is op dit moment.
Ik vertelde Janno dat de Spotify SDK nog een beta status heeft. Janno vertelde dat ik nog kon kijken of ik eventueel iets met een socket kon doen als het qua tijd niet teveel werd en belangrijker: of Spotify in deze fase dat soort verbindingen ondersteund. 



Werkwijze
Samen met Ramon
Sprints van een week -> todo’s persoonlijk en issues (met templates)
Planning


## Learning goals and reflection
| _Course_         | _Learning goal_ | _Reflection_ |
|:----------------:|---------------|-------------------------------------|
| **Web-app from scratch**  | _checking how_ | During CSS to the rescue I just plain CSS.
| **CSS to the rescue**  | _You understand the broader scope of CSS_ | During CSS to the rescue I just plain CSS.
| **CSS to the rescue**  | _You understand the broader scope of CSS_ | During CSS to the rescue I just plain CSS.

## Other learning goals and reflection

| _Learning goal_               | _Reflection_ |
|:---------------------:|---------------|
| **Learning to improve my workflow and organise code.**  | Especci



## Conclusion