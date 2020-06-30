## ~Table of contents~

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
This week Nuxt was setup, but all the communication and external data wasn't there yet. Before we went ahead with that, I talked to Janno about how to best manage all that different data and manage the components in relation to that data.

Janno suggested some generic data functions, and aside from that he said that we can't avoid API specific modules because Instagram, Youtube, the newsapi and Spotify are completely different. 

So I made sketches to keep an overview and to sketch out how I see the architecture in front of me. That was very usefull.

![overview sketch](https://github.com/Ramon96/aria-1920/blob/master/docs/images/overview-architecture.jpeg)
![overview with other APIS](https://github.com/Ramon96/aria-1920/blob/master/docs/images/com.jpeg)

I setup serverMiddleware for the Spotify flow, so then I suggested putting the serverMiddleware modules in their according folders to seperate that logic and keep it tidy. We did that the same with the components and that worked out really well.

- Redis, uiteindelijk minder mee gedaan, maar valt op z'n plek
- Middleware property anonymous, api watchers
- Nuxt, component on ready draai, en bleef ook in andere routes draaien op achtergrond, maar buggy
- Toen gekozen voor sdk logica in default layout en dan via de store met search component communicatie
- Api express server middleware


~Joost wilde liever dat hij liedjes kon zoeken i.p.v. overzicht van liedjes.~

So I started with implementing that.
Code snippet how we search and how a debounce should have been in place, but in the end was disabled for testing and because it didn’t quite work the way we wanted it to work


~- Debounce geprobeert on input, maar ging niet lekker, kan nog gefixt worden~

~- Redis, uiteindelijk minder mee gedaan, maar valt op z'n plek~
~- Middleware property anonymous, api watchers~
~- Nuxt, component on ready draai, en bleef ook in andere routes draaien op achtergrond, maar buggy~
~- Toen gekozen voor sdk logica in default layout en dan via de store met search component communicatie~
~- Api express server middleware~

Joost rather wanted to be able to search for songs instead of an overview of the last saved songs.
So I started with implementing that but before I started, I had to make a sketch to understand how the flow of data would possibly occur.

![sib-communication](https://github.com/Ramon96/aria-1920/blob/master/docs/images/com-sibling%20-comp.jpeg)


```javascript
 <SearchField ref="search" @getTracks="onSearch" />

      <ul v-if="tracks.length" id="track-list" @getPlaying="getTrack">
        <Track v-for="track in tracks" :key="track.id" :track="track" @click.native="getTrack(track)" />
      </ul>
```

Within the SearchField component there's an input field:

```javascript
<input @focus="focus" id="search" ref="search" type="text" name="search" v-model=trackTerm @input="getTracks" placeholder="Search tracks...">
```

There's an input event on the the field which triggers the components getTracks method that I made. The method looks like this:

```javascript
 async getTracks () {
      const data = await this.$axios.$get(
            `/api/spotify/search/`,
           {
             params:{
             track: this.trackTerm
           }
       })

            if(!data.error){
            const { 
                data:{
                  tracks:{
                      items
                  }
                }
            } = data;

          
                // console.log('data', items)
                this.tracks = items
                this.$emit('getTracks', this.tracks)
            }
```

Now how to get the search results back up to the parent? 
I learned that you can emit data and states back to the parent and then listen for that emit in the parent.
Right now it emits the getTracks event with the tracks we got from the server.

The /api/spotify/search/ endpoint does the following:

```javascript
  router.get('/spotify/search/', async (req, res) => {
    try {
      const access_token = await getAccessToken()
      const response = await axios.get(
        `${spotifyBaseUrl}search?query=${req.query.track}&type=track`,
        {
          headers: {
            withCredentials: true,
            Authorization: `${access_token}`
          }
        }
      )
      const { data } = response
 
      res.send({
        data
      })
    } catch (err) {
      console.error(err)
      res.send({ error: err.message })
    }
  })
```

This gets the term the user inputs. The data gets fetched from the Spotify API and then it gets send back and we pick it up on the client again.

```javascript
   onSearch (value) {
      // console.log(value)
      this.tracks = value
    },
```

Because the data is then emited to an event, the parent picks that up and asigns the track data there.

```javascript
<ul v-if="tracks.length" id="track-list" @getPlaying="getTrack">
   <Track v-for="track in tracks" :key="track.id" :track="track" @click.native="getTrack(track)" />
</ul>
```
Because we loop over that data with the Track component, that data change is detected and the DOM gets updated.


#### Week 4
This week I did a lot of refactoring work. For instance the SDK player logic where the selected track is actually playing should be in a place where you can use it across pages. It was hard to find something like that on the WEB or some sort of tip or help, because the SDK itself is pretty new. So after a long time of research, I thought to myself, I think I have a soltution. I didn't have much research to back it up, but now it was time to just try it out. 

I figured I could put the player component inside the default layout of nuxt along-side the nuxt application component. This way it gets introduced to all the pages which use the default layout. The challenge however was the way the player component should now communicate with the other components. 

Long story short, I got introduced further into the Vuex store and when you click on a track component now the currently playing song gets updated and the player component is listening to that store change.

From the search page if you click on a track, this is the line that commits the new state to the store:

```javascript
   this.$store.dispatch('player/updateTrack', value)
```

Then in a store file, I handled it like this:

```javascript
export const actions = {
............................................

 updateTrack: ({ commit, state }, currentlyPlaying) => {
        commit('setPlayingTrack', currentlyPlaying)
    },
```

The action pushes the state change and triggers a mutation to the state 

```javascript
export const mutations = { 
    setPlayingTrack(state, currentlyPlaying){
        state.currentlyPlaying = currentlyPlaying;
    },
```

And the state gets updated, this is the initial state:

```
export const state = ( )=> ({
    currentlyPlaying: {},
    isToggled: ''
});
```
##### Next level pair programming
This week Ramon and I decided to actually meetup in real-life. That was a lot of fun mainly! It was quite relaxed and I really good for the colaboration as well. We sat across the table and we helped each other out.

#### News API
Ramon and I got the newsAPI up and running the week before. But now we loaded in all the posts with a max of 20. That's too much at once. 

So we should disclose them differently.

Pagination would have been a next step and I got an idea about that covered, but we didn't quite came there and the idea worked now and we had other important stuff to focus on as well.

```javascript
    loadMore () {
      // console.log(this.loadedArticles)

      const postOffset = this.articles.length
          this.articles = this.loadedArticles.filter((article, i) => i < postOffset + this.offset)
      if(this.loadedArticles.length > this.articles.length){
        console.log(this.articles)
      }else{
         this.showLoadMorebtn = false
      }
    },
```


Then the data within the app had the wrong format. We know that Javascript and dates can be a pain. So I used MomentJS to format the dates:

```javascript
   formatDates (articles) {
      return articles.map(article =>{
        return {
          ...article,
          formatedDate: moment(article.publishedAt).format('DD MMM. YYYY').toUpperCase()
        }
      })
    }
```

#### Week 5 Ending sprint



### And then it struck me... I understood the asyncData cycle
It was quite late when I was thinking about it. And yes in the last week. Just randomly, I was thinking, when it all came together. Right now we use the data method to define what we want and then with async methods we get the data within the mounted lifecycle. That means the components get loaded and then the data gets fetched and assigned. Not really perfomant and nice. But we didn't really know better and trust me, I tried to find out. 

Maybe it is because everything was new and then it just takes some time to see the bigger picture. I really invested a lot of time it reading docs, fora, tutorials etc. But some things just didn't make really sense yet. Until I was thinking about ```javascript <nuxt-link> ``` and the way it can prefetch the page you're the link leads to when the nuxt-link is within the viewport. 

I was testing it and I saw the page, but the content wasn't really there yet. Only a gradient background. Well weird, why prefetch it then? Because we should've gather the data within the asyncData method. Because that actually gets SSR before the components and everything even exist. 

If you enter a page directly the first time you enter it again and the asyncData method is defined, the data and the logic within there gets handled on the server and send back to the client.

If however you enter that page via a link, the request is taking place in the client but to our server which does the same actions, sends back the parsed HTML snippet and gets merged with the current state.

This is something I tried to fix in the end, but with two days left we had more to focuss on like bugs, styling details and documentation.


### Instagram 
Then we had another issue. We tested the data we kinda scraped from Instagram inside our local enviroment. This worked perfectly but once we pushed it to the live Heroku server we got errors and we couldn't reach Instagram. Ramon was desperate to find out and then I joined in to look with him.

We both couldn't find anything. It took us a long time of figuring out what was actually happening. Ramon thought it could be maybe because Instagram blocks something. And we found out that's the case.

So then we thought, okay lets take a look at some existing Instagram scrapers. We asked Gijs en Menno about the topic because they seemed to have conquered this challenge already. Gijs had some tips and pointed out some scrapers we could use. We tried them, and one of them worked, the problem was however, same problem when we put it on Heroku. 

Gijs and Menno also mentioned we can put a server in between to handle the data. However we didn't succeed yet. We were pretty desperate. We used Nanogram.js, which could retrieve the data, also on the Oege server. But that was a client-side scrapper and we needed some sort of enpoint which could return the processed JSON. If Heroku was no option, I started looking for a PHP scraper because we could use that. We tried to do it manually first with cURL requests, but it constantly returned the Insta login page and blocked our request.

I found one and made a fake insta account so I could use the credentials within the scraper to retrieve what I need. With a $_GET['username'] global var I retrieved the username we needed from our app.

This is a short snippet that does the main thing:

```PHP
$instagram->login();
$instagram->saveSession();

$user = $_GET['username'];

$medias = $instagram -> getMedias($user, 25);

$shortcodes = array_map('getShortCodes', $medias);

echo json_encode($shortcodes);

function getShortCodes ($item){

   $id = $item->getId();

   return Media::getCodeFromId($id);

}

```

It echoes the encoded JSON, retrieve it within our API manager and then we send the response back again.




## Learning goals and reflection
| _Course_               | _Learning goal_ | _Reflection_ |
|:----------------------:|-----------------|-------------------------------------|
| **CSS to the rescue**  | _You understand the broader scope of CSS_ | During CSS to the rescue I just used plain CSS because it was about a better understanding on CSS itself, not precompilers like Sass or Lesss. It was also only one big file targeted on multiple pages. During this project, we got to work with scoped styles. These can seem easy, but can get really complex. Especially when you started of with some sass files with page styling and everything else and now you have to work component based. I've learned that since the project architecture is really different, you also have to think different with CSS. It feels weird to repeat yourself sometimes and that it's inline, but it's faster and it was nice to experience another way of implementing CSS. Global styles can be defined as well though to keep it a bit more dry.
| **WAFS**  | _How to deliver a SPA experience while keeping accesibility and SEO high_ | At first we used HBS to render things on the server. Then we also had to render things on the client. I didn't have experience with the using a mix a both this much. So what I did at first was making HBS templates which needed to be on SSR and then parts that needed to be filled in on the client were escaped HBS expressions. In the end when we started to use Nuxt however it became a little different. Nuxt has two modes, SPA and Universal. We went for Universal because otherwise it kinda misses the concept of Nuxt after all. What happens in short is that Nuxt renders content on the server on the first request which is it's core difference between a Nuxt Universal app and a regular SPA where an empty HTML file is send to the browser for the CS JS be loaded, to inject HTML. But that way a split second or a few seconds the website is just an empty HTML. This is bad for SEO. Nuxt renders it on the server and further on requests go to our backend where HTML is parsed and send back. From then on Vue takes over the parsed HTML with data, makes it dynamic, does request to our API Express server and Nuxt renders those snippets SSR and then merges the data change efficiently with the frontend.
| **PWA**  | _How to improve page loads and perceived performance_ | One of the many cool things I've discovered while using Nuxt is ```<nuxt-link to="">```. Nuxt is magical and very smart. In the begining I didn't know the exact difference between a regular link or a nuxt link. Later on it became all more clear. A cool thing about a nuxt-link is that if it comes into the viewport, Nuxt can prefetch the content of the route. That means that the moment the link is visible, it can get the page where it leads to and make it ready. And with the asyncData method you can do requests to the server before the creation of components etc. 
| **RTW**  | _How to manage lot of data and keep realtime and non-realtime data more in sync_ | I've learned to use Sockets, but what to do when you can't use sockets because a platform you interact with doesn't support it? And how to manage states while your app communicates with so many resources? I've learned that keeping track of the Spotify playtrack is a challenge, but a bigger challenge is to do it two ways (and even more later). With that I mean: you can put on a song within the app, but you can also put on a song on Spotify somewhere else when it's connected to Aria and then Aria should update it's state and all the content.

## Other learning goals and reflection

| _Learning goal_               | _Reflection_ |
|:---------------------:|---------------|
| **Learning to work more clean and more consistent**  | Ramon setup Eslint which can be a pain in the ass sometimes because it was quite strict at first. But after a while I learned to see and use it more like a tool instead of a police officer punishing me. Also working in branches and working with milestones helps a lot by keeping overview on the project. Althoug I have to say in the end I commited less often out of a bad habbit. But it definitely changed my workflow and I'll keep on working on it.

| **Working together remotely**  | Working remotely felt very unnatural at first. But we nailed it. We got the tip of Joost to do more actual pair programming. So not just calling all day with each other, but to take over each other's screens and to conquer challenges together. We rock it now and I think there's a lot personal growth in there because I've experienced different times where it was really hard to focus at home, or where communication or the overview on the project and or contributers doesn't go the way you would want.

## Other
* Learned that there is now perfect way, no perfect tech stack. It's all down to the choices you make that moment and if you come close to a good product or prototype you can be glad and proud. You can always keep on improving, but for now this is it and Joost is happy, we learned a lot, we are happy.

* Learned that working in sprints and involving the client at least once a week saves a lot of stress. Also learned that tweaking the design details with the presence of the client is good because this saves a lot of time and everyone involved sees direct changes.

* Learned again that if you don't take on the challenge of learning something new, you'll never find out how it's gonna work out and you won't get out of your comfort-zone. I think we had a long way to go by learning Nuxt and all the complexity that came along, but we did it. We didn't conquer Nuxt entirely, but we have a good idea now. And now we saw the other side of the spectrum from using frameworks or not at all. 

* Learned that you need to protect yourself and make a lot of time for documentation and other bussiness. Because changes and improvements will keep on coming anyway. Even though me myself sees a lot of improvements and features we could've made. It's good to let it go and be clear to the client and to yourself. Everyone benefits from that.

## Reflection and conclusion
This minor and this Meesterproef was a rollercoaster. I've learned so much. Sometimes but falling and getting back up again. That's maybe a little dramatic, but you go through a process constantly where "failing" sometimes occur, but is the only option to get back up again with more wisdom.

I've learned to collaborate even better. We get along really good, but sometimes even that can get in the way. I think everyone has that. At some point you're just a bit frustrated because it doesn't go the way you want, you thought you figured it out and then you all of the sudden you realize you're not really there yet. So I a process alone and together doesn't go perfect. Never goes perfect (we were pretty damn perfect), but I learned to not take it too hard. Not to get stuck into it. Just, let it be and know that tomorrow is new day and then you can rock again. And there is always a solution and I'll get there, we'll get there and we proofed that once more.

I also learned why Nuxt exists. It took me some time to see the actual bigger picture, but I got it and I'm really proud I can explain now why you'd go for Nuxt or when you should not. Last year during the Tech Track later during the minor I've learned to get a good understanding of the core concepts of JS and other languages before diving into frameworks. Now it was time and it was good to be on the other side of the spectrum to check out why you actually would use a framework.

At first though I was really enthusiastic about Nuxt, but it has a pretty big learning curve when it's all new to you. It was confusing and frustrating many times. But I kept on going on. But there were moments where I thought about whether it was the right choice or not to go along with Nuxt. But then I thought, if you don't try something new, you're never gonna find out and you'll never get gain that knowledge. We stripped Nuxt all the way down and because we kept on going and didn't give up, we made it to the finish-line anyway. Yes we could've had more features I thought, but no, we know what we did, we know how much power, time and energy we put into it. We know. If someone would disagree.. So be it, we put everything into it and I'm really proud of what we achieved. And that's what matters.

Besides that I've learned so much more, about the JAMstack, about prerendering, SSR, Client-side rendering, about hydration, hybrid / universal apps, benefits and downsides, real-time polling instead of sockets, state management, making your own API, and so so many more things I can't all put together right now.

I'm proud of Ramon and myself. We did really damn well together. I'm not just saying that as a friend, but also as a design and developer colleague. We grew so much individually and together. I've learned so much of him. We're a great team and this is definitely not the end of it.

### Thanks to the teachers
Koop, Joost, Laurens, Vasilis and many others, thanks a lot. I can't address it too much. With your help, feedback, energy, presence, we were able to have a once in a life-time experience. I really think it is. I'm proud that I was part of this unique minor. I'm never gonna forget this.

Thanks again! And till we meet again!
