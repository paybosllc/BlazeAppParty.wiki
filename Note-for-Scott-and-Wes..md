Scott and Wes,

## Background
Your podcast is great and provides great insight into many of the different technologies and platforms being used for web development. Before there were web-application frameworks, I was developing software for many different computer systems. I've been listening to your podcast for about 3 years. I started listening to you when I started working on a project that was using react-native. 

I just wanted to provide you some insight on my web-development learning journey.

Most of my career I have developed client side applications (Windows, Unix, Mac (before OSX), and Android). I even did some Netware. I have programmed mostly with C++, C#, and Java. I also worked on a Java Spring solution for backend development.

## Development Information

Over the Christmas Holiday I created a Jeopardy like game for my family, but I didn't want to use poster-board and paper to create a game board. So I took a couple of hours and created a basic application using C# on Windows.

To share this with others, I wanted to do a PWA so it could just be a website and not have to download an actual application to the client.

I'm not completely sold on react and react-native, mainly because of all the additional libraries that our team is using for development. There is redux, redux-saga, react-navigation, etc. Other issues with regards to threading and rendering that require memoization, debounce, etc. And the fact that you have to utilize useState just to manage changing a count variable--feels very odd to a traditional programmer.

From you podcast I heard all of the promises around Svelte. So I decided I would try and replicate my application using Svelte. After a couple of weeks of working on a web-app part time I had something that was working on my own development system.

Interestingly when I published this to Netlify, it did not work the same as it did on my development system. The buttons I created for gameboard do not work. I bring this up, because I think this is an example of what happens to a lot of new web developers. There are so many things that seem to have a potential for breaking. I remember hearing Wes talk about his "White Page Gatsby" issue that he has to debug.

Anyway, I have not debugged my svelte issue, but the code is available if you want to look at it. Also on your podcast, I have heard you talking about WASM. I did stumble onto Microsoft's Blazor technology which is based on WASM. This might be a good topic for your podcast.

I ended up doing another application using Blazor, that took me considerably less time. It took me less time because I had already done this once in Svelte, so I kind of knew how I could lay it out. Secondly, the C# bindings and interactions were much simpler than Svelte, and way more simpler than React.

I also posted this to Netlify and it does have a slower load time due to the .net runtime being downloaded, but it actually works, and seems very performant.

## Next Steps

I'm thinking about doing a SolidJS, or Next.js version just to make another comparison, but this exercise did show me how WASM might be encroaching on web development because you can now do websites with minimal JavaScript.

## Links
### Code
* Original gameboard app (https://github.com/paybosllc/jparty)
* Latest Windows UI framework (https://github.com/paybosllc/JAppParty)
* Svelte Version that works in Dev but not Production (https://github.com/paybosllc/jsvelteparty)
* Blazor Version (https://github.com/paybosllc/BlazeAppParty)

### Sites
* Svelte Site with non working buttons (https://clever-baklava-a1b8d9.netlify.app/)
* Blazor (WASM) version (https://merry-crisp-400eff.netlify.app/)
