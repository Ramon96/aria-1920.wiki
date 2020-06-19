## Week 1

### Opzet van een goede samenwerking
De eerste week heb ik gekeken hoe we ervoor kunnen zorgen hoe we het beste kunnen samenwerken. 
Ik ben begonnen met het inrichten van de github repo.

#### Project board
Ik heb een Project board aangemaakt in een kanban style, deze is geautomatiseerd zodat we zelf niet al teveel het bord hoeven te onderhouden. Dit is super handig tijdens het samenwerken, je kan zien wie welke feature aan het bouwen is en welke feature's je zou kunnen oppakken. Doordat je kan zien wie welke feature heeft gebouwd weet je ook aan wie je wat zou kunnen vragen over de betreffende feature. 

#### Issue's template
Ook heb ik een issue's template aangemaakt. Dit zorgt ervoor dat wanneer je een issue inschiet je ervoor zorgt dat hij aan de opgezette richtlijnen voldoet. Zo is de ingeschoten issue voor iedereen in het team duidelijk.

#### Project opzet
Ik heb met Express een basis opzet gemaakt van het project die Tomas kan clonen, dit zodat we dezelfde folder structuur zullen hebben. 

#### Code conventions
Om ervoor te zorgen dat Tomas en ik op dezelfde manier onze code schrijven hebben we afspraken gemaakt over onze code conventions. Om ons hieraan te houden maken we gebruik van Eslint. Met Eslint kunnen wij de gemaakt afspraken opslaan in de configuratie. Wanneer een van ons afwijkt van de gemaakt afspraken zal onze code editor een error geven, en zijn we geprompt om deze op te lossen.

#### Branchen
Ook hebben Tomas en ik afgesproken om niet rechtstreeks in de master branch te werken, dit om vele merge conflicts te voorkomen. We hebben afgesproken dat we beide in een eigen branch werken. Als we naar Master willen mergen spreken we af om dat samen te doen. 

#### Todo tree
Tot slot maken Tomas en ik gebruik van een VSCode plugin genaamd Todotree. 
Met deze plugin kunnen wij in onze code Todo's defineren. We krijgen dan in onze plugin een lijst met de todo's die we aanmaken, en we kunnen dan allebij in onze tijd ernaar kijken als we even niks te doen hebben. Dit zijn typische kleine taken van, // Todo remove the console log's, // Todo add comments to explain this function.

### De ontmoeting van Joost
We hebben deze week Joost ontmoet, hij heeft ons uitgelegd wat hij van ons tijdens deze opdracht verwacht. Het was precies wat we hadden verwacht van de case. Ook vertelde Joost waar de Prioriteiten lagen en hoe hij verwacht dat het eruit zou zien. Hierover kan je in de readme lezen. 

Na het gesprek zijn we gelijk begonnen met het schrijven van de debriefing, toen we de debriefing dinsdag hadden bleek dat wij de opdracht goed begrepen hadden en had joost nog duidelijkheid gegeven waar dat bij ons nog nodig was.
We zijn uiteindlijk begonnen met het implementeren van de style's van spotify en de spotify SDK. 

## Week 2

### Coaching gesprek
We hebben van onze coach als tip mee gekregen om ons meer op de style te focussen omdat Joost visueel gesteld is. Dit advies hadden we meteen opgevolgd
Toen we Joost ons werk lieten zien was hij verast met wat we allemaal hadden en was hij erg blij met onze voortgang. 

### Code en Design review
Uit de Code review hadden we als tip meegreken om aan pair programming te doen. Samen op 1 computer te werken. Het heeft veel voordelen
* Het is leuk
* Het bespaard het later uitleggen van elkaars code
* Betere code qualiteit
* Je leert elkaar

Omdat dat Tomas als tip had meegrekren om het project in Nuxt te gooien zag we de ultieme kans om dit in te gaan zetten.

Voor de design review had ik gevraagd hoe we ervoor kunnen zorgen dat blinden mensen op de hoogte gesteld worden van onverwachte pop-ups, koop gaf aan dat we dat kunnen bereiken doormiddel van Aria labels.

Tijdens de pair programming hebben we hele mooie voortgang kunnen maken en zijn we doormiddel van nuxt net zover gekomen als we voorheen waren, alleen moet ik wel zeggen dat het nu allemaal net even iets complexer zit dan voorheen. Ik begon sneller me aandacht te verliezen omdat ik nog niet zo goed bepreep hoe nuxt in elkaar zat. Ik kon me wel nuttig maken door ervoor te zorgen dat nuxt onze herbruikbare assets kon inladen.

In nuxt heb je diverse mapjes voor verschillende doeleindes. Mijn eerste doel was om ervoor te zorgen dat we een main scss bestand hadden die we konden inladen. 

Binnen de scss bestand heb ik wat globale classes aangemaakt. (Je wilt in nuxt namelijk per component de speciefieke stylingen toepassen).
In de configiratie van nuxt kon ik dan doormiddel van `'@nuxtjs/style-resources'` styles inladen. 

```javascript
  styleResources: {
    scss: [
      '~/css/main.scss'
    ]
  },
```
vervolgends heb ik de lettertypen in een assets folder kunnen stoppen en in mijn main.scss kunnen inladen doormiddel van `../assets/`
Ook heb ik in de scss een functie toegevoegd waarmee je kleuren kan inladen. zo kan je bijvoorbeeld op een element color(Primair) aanroepen. als je dan in scss de primaire kleur veranderd dan veranderd dat door het hele bestand.

Het inladen van al deze bestanden ging in het begin niet helemaal soepel om dat ik nog niet helemaal begreep hoe dat werkte.
je kan je folders namelijk op meerdere manier localiseren binnen nuxt.

## Week 3
Deze week ging een stuk beter voor mij. Ik had meer het idee dat ik meer actief kon deelnemen aan het project omdat ik de omgeving beter begon te begrijpen. Ik kon eindelijk met nuttige suggesties komen en zelf ook het een en andere functionaliteit bijdragen. Ik heb me deze week bezig gehouden met de componenten van de Api's. Ik heb de componenten eerst opgebouwd dat ze hardcoded werken en dan is het mijn plan om ze daarna dynamisch op te zetten.

Met hardcoded bedoel ik dan dat ik naar een url fetch waarvan ik zeker weet dat hij bestaat. Als ik er zeker van ben dat het werkt kan ik er later een dynamsiche handle aan hangen. De api's worden als volgt ingeladen.

in onze api folder maken we een folder van de api die we gebruiken bijvoorbeeld youtube.
dan ziet de folder structuur er ongeveer zo uit:
```
api
|- youtube
 |- youtube.js
|- instagram
 |- instagram.js
...
```
Binnen die folder laden we dan express in en axios.
wanneer de gebruiker dan op de route komt van onze api dus `https://aria-hva.herokuapps.com/api/{naamvandeapi}/data/{urlVanHandel}
dan maken wij doormiddel van axios een call naar de api. 
Vervolgends [destructure](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) wij de array om de gewenste waardes eruit te halen en sturen we dat terug naar het component die de call maakt.

Dat ziet er in code zo uit:
[youtube.js:](https://github.com/Ramon96/aria-1920/blob/master/api/youtube/youtube.js)
```javascript
const express = require('express');
const router = express.Router();

import axios from 'axios';

async function getUploadsKey(username){
    const youtubeData = await axios.get(`https://www.googleapis.com/youtube/v3/channels?part=contentDetails&forUsername=${username}&key=${process.env.YOUTUBE_KEY}`)
    const {
        items: {
        [0] :{ 
            contentDetails: {
                relatedPlaylists: {
                    uploads
                }
            }
        }
    }
    } = youtubeData.data


    return await getVideos(uploads);
}

async function getVideos(uploadsKey){
    const playlistData = await axios.get(`https://www.googleapis.com/youtube/v3/playlistItems?part=snippet,contentDetails,status&playlistId=${uploadsKey}&key=${process.env.YOUTUBE_KEY}`)

    let videos = playlistData.data.items.map(item => {
        return item.contentDetails.videoId
    })

    return videos
}

router.get('/youtube/data/:url', async (req, res) =>{
    try{
        const videos = await getUploadsKey(req.params.url)
        res.send(videos)
    }
    catch(err){
        console.log(err)
    }
})

module.exports = router;
```


## Week 4
Dit was de leukste week van het project. Waarom? Tomas en ik zijn samen gekomen, lekker logeren en hebben er iets gezelligs van gemaakt. We hebben lekker een muziek op de achtergrond aangezet en we zijn lekker aan het werk geweest.

![fun](https://media2.giphy.com/media/3o85xjSETVG3OpPyx2/giphy.gif)

Ik heb me deze week bezig gehouden om de Api's dynamisch samen te laten werken en om ze eruit te laten zien zoals ze ontworpen zijn. Ook heb ik ervoor gezorgd dat als het nummer veranderd dat de componenten updaten.

![navigating app](https://github.com/Ramon96/aria-1920/blob/master/docs/images/Playing%20-%20Enter%20Sandman.gif)

In nuxt kan je componenten "Watchen", componenten zien in nuxt namelijk zelf dat er een verandering plaats heeft gevonden en geeft dan een zeintje aan het component. 

Dat zie er zo'n beetje zo uit:
```javascript
  watch: {
    ythandle: function(newHandle, oldHandle){
      this.getVideoIds();
    }, deep: true
  },
  methods: {
    async getVideoIds() {
      const videos = await this.$axios.get(`/api/youtube/data/${this.ythandle}`);
      this.ids = videos.data;
    },
    init() {
      this.getVideoIds();
    }
  }
```

Er moet nog wel gekeken worden dat als een handle niet aanwezig is (De artiest maakt bijvoorbeeld geen gebruik van Instagram) Dat de component uit de vieuw word gehaald.

Ook hebben ik voor een lastige keuze gestaan.
We hebben een slider nodig, gaan we deze nou helemaal zelf bouwen of gaan we er een gebruiken die al gemaakt is.
Ik heb ervoor gekozen om een slider binnen te halen genaamd swiper. 
De rede hiervoor is omdat hij niet alleen makkelijk te configureren is, maar hij ook meteen mobiele support heeft (en accesebility als het goed is)
Als de klant dan wijzigingen aan de slider wil zien dan hoeven we teminste niet al te veel werk uit het raam te gooien en kunnen we makkelijk wensen tweaken/schrappen.

Het blijkt dat heroku is geblacklist waardoor de instagram embed niet werkt wanneer hij gedeployed is. Hier baalde ik ontzetten van en heeft me flink in een slechte bui gezet. Volgende week is een nieuwe week dus ook weer een schone start.

## Week 5

Tijdens de laatste week hebben we een hele strakke planning genomen. 
Tomas en ik hebben alle belangrijkste taken genoteerd en hier issue's van gemaakt.
Ook hebben we joost deze week zeker elke dag minimaal 5 minuten gesproken.

We gingen de laatste week nog als een speer, we hebben belangrijke bugs uit het programme gevist en zoveel mogelijk styling iteratie's aan gegaan.
Dan hebben we het wel over kleine tweaks. Pixeltje van de titel er bij ruimte daar eraf padding hier margin daar. Toch zorgen al die kleine beetje's dat het er net iets mooier uitziet en net iets soepeler loopt. We hebben deze week ook ons probleem met instagram opgelost en daar ben ik heel blij mee. De truc zat het hem erin om op een ander domain met php instagram te scrapen (misschien niet helemaal etisch) en dan naar dat domain te fetchen. We hebben nu onze instagram posts en dat was voor ons het belangrijkst. 

Joost is ontzettend blij. Hij zegt dat de uitkomst van het project er precies uitziet zoals hoe hij het voor ogen had. Dat zet bij ons natuurlijk ook een glimlach want we hebben natuurlijk ontzettend ons best gedaan en maximaal ingezet. Zowel Tomas als ik zijn erg blij met het eindresultaat en hebben verschikkelijk veel geleerd. 

Doordaat we al onze planning op github hadden was alleen een beetje bij elkaar. We konden snel door onze issue's heen vliegen het was voor ons altijd duidelijk waar we aan konden werken. 

# Leerdoelen en reflectie


| _Course_         | _Learning goal_ | _Reflection_ |
|:----------------:|---------------|-------------------------------------|
| **Web-app from scratch**  | _Hoe onderhoudt je meerdere API's op een pagina_ | We hebben veel naar api's gekeken. We onderhouden onze api's momenteel door een api folder. We kunnen dan een route aanleggen naar onze api en vanaf daar onze informatie binnen halen. We zouden dit nog verder kunnen enhancen door Graphql te gebruiken. Dan kunnen wij query's aanleggen om overzichterlijker met onze api te communiceren. 
| **CSS to the rescue**  | _Hoe kan je ervoor zorgen dat je team dezelfde style toepast als jij_ | Dit hebben wij opgelost doormiddel van SCSS. In het hoofd bestand van ons project hebben wij SCSS functie's kunnen maken. Onz team kan dan ipv met de hand kleur codes te moeten te typen zeggen dat hij gewoon de belangrijkste kleur wilt. of een class op een element zetten die al van te voren gestyled is. op die manier lijkt de app door de hele applicatie alsof het door dezelfde persoon opgemaakt is.
| **Progressive web apps**  | _Hoe zorg je ervoor dat je content op de server html inlaadt in plaats van pure javascript_ |Door Nuxt te gebruiken krijgt de server in plaats van pure javascript HTML aangeleverd. Dit zorgt ervoor dat de SEO een gigantische boost krijgt. De app is volgends nuxt ook meer progressive.
| **Browser technologies**  | _Wat kan je doen als iets niet helemaal werkt voor specifieke browsers maar je wel de functinaliteit wilt gebruiken_ | Dit klinkt misschien als een simpele oplossing maar met een @supports tag kan je behoorlijk ver komen. We kwamen oplossingen tegen die alleen in chrome ondersteund werden maar wel ideaal in onze applicatie was. bijvoorbeeld het afsnijden van text na 2 zinnen. Zo hebben wij de keuze gemaakt om de app in chrome zo prachtig mogelijk te maken, en alles wat geen chrome is zo **bruikbaar** mogelijk. 


## Other learning goals and reflection

| _Learning goal_               | _Reflection_ |
|:---------------------:|---------------|
| _Hoe zorg je ervoor dat je team dezelfde code style als jij hanteerd?_  | Je kan hier natuurlijk hele duidelijk afspraken maken, maar deze kunnen op een goed moment verwateren. Een betere oplossing is om ESlint in te schakelen. Daarmee kan je regels opzetten waar je team zich aan moet houden. Dit forceerd dat je gezamelijk in de zelfde code style schrijft en blijft het voor andere goed leesbaar.
| _Hoe ga je samen tewerk zonder elkaar in de weg te lopen?_  | Git is heel erg goed in het oplossen van dit probleem. Je kan namelijk met samen met branches werken. Je maakt een branch aan voor de feature waar je aan werkt en zodra je klaar bent spreek je met je team af om te mergen. Dan ga je gezellig samen zitten en kijken wat er wel en niet in de code thuis hoort. In het geval van een merge conflict is [Kdiff3](http://kdiff3.sourceforge.net/) een hele fijne mergetool. Een mergetool geeft een visuele representatie van de conflicten die je net wat makkelijker kan oplossen als je het ziet.
| _Hoe zorg je ervoor dat iedereen weet wat hij moet doen?_  | Dit is misschien een beetje voor de hand liggend. Maar alles op een plek houden helpt enorm goed. Je kan op github namelijk een project board aanmaken. Dus wanneer je teamlid een probleem oplost ziet hij meteen wat er nog open staat. Ook ziet hij meteen waar jij mee bezig bent. Dan voorkom je dat je beide het zelfde issue fixed, of dan denkt je teamlid: "hey dat probleem heeft extra toelichting nodig, ik zie dat hijhaar daar aan werkt. laat ik hem/haar eens helpen"


# Reflectie

![reflection](https://media0.giphy.com/media/1yTgjxf7VFuyblxmDe/giphy.gif?cid=ecf05e470634abb3d378c4770476a2c6c659bbbe6fb1ab97&rid=giphy.gif)

Ik heb deze 5 weken onzettend veel geleerd en ik zou zeggen dat ik op alle vlakken wel gegroeid ben. Ik heb geleerd hoe je effectief moet samen werken. Ook heb ik iets beter geleerd hoe je met een opdrachtgever moet omgaan. Ik heb gemerkt dat een opdrachtgever vol met inspiratie en ideeen zit. Ik denk dat ik in het vervolg moet leren om dat een beetje afteremmen. Op een goed moment kwamen er berichtjes van kun je dat een pixeltje groter maken en dit een pixeltje kleiner. Ik vind dit helemaal niet erg en ik vind het leuk om de klant blij te maken, maar aan de andere kant kan ik het ook wel voor me zien dat dit behoorlijk uit de hand zou kunnen lopen. 

In een framework als Nuxt werken was me ook wel een ervaring, IK vind het lang niet even makelijk om te zien wat voor magie Nuxt allemaal voor mij aan het doen is. Soms is het namelijk een beetje hocus pocus. Maar aan de andere kant kan ik er ook wel weer de power van inzien, op het moment dat het kwartje bij tomas en ik begon te vallen kwam er wel een flinke vaart inzitten. De volgende keer dat Tomas en ik met Nuxt aan het werk moeten zal die vaart er ongetwijfeld vanaf het begin meteen inzitten en kan je projecten 3x zo snel afronden. 

Ook heb ik geleerd om met tegenslagen om te gaan. Het was ons niet gelukt om instagram feed binnen te krijgen en we hebben 5 dagen vastgezeten met die probleem. Met hulp van Tomas heb ik geleerd om je niet te snel uit het veld te laten slaan, en gewoon kalm te blijven. "We hebben voorheen problemen gehad waarvan we dachten dat we het niet konden fixen, dus dit moeten we ook wel kunnen oplossen".

Door nuxt ga je ook leren in componenten te werken. Dit zorgt ervoor dat je je problemen ook kleiner maakt waardoor je ze makkelijker kan oplossen. 

Doordat we ook met diverse Api's hebben gewerkt hebben we ook geleerd hoe we ze effectief aan elkaar kunnen knopen en wat mogelijke problemen kunnen zijn.