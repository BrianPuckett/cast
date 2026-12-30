12/28/26

I set-up a a chatgpt dot agent I named Minnow to watch when I post to my blog.  Also I educated about my interest in the open web and Dave Winer's efforts in creating a browser that uses Markedown.  This morning it alerted me as follows:

*Dave opened a FeedLand test today that fits your Open Fandom idea beautifully. I just verified [NBA River](https://nbariver.com/): a curated OPML list becomes a public news page with stories from independent publishers, no reader login required.  Imagine the same thing for a band’s entire fandom. We could test it with your WordPress and Live Playlists feeds before building any reader ourselves. Dave’s invitation and setup [instructions](https://github.com/scripting/feedland2/issues/12). He’s seeking feedback this week.*

This is exactly what I want to do to allow musicians to create dynamic opml list of whom they follow and be able to share them with their fans and fellow musicians.

Unfortunately,  I appear to be having authentication problems logging in to both Feeland.com and wordland.org.

I followed the [steps at](https://github.com/scripting/feedland2/issues/12) Here are the steps as I tried to recreate the error.

1. My account is puckettbrian@gmail.com
2.  I went to feedland.com
3.  I was prompted to log-in using Wordpress.com which I did, I thought, successfully
4.  My feed list appeared, so I thought everything was ok.
5.  From the drop downlist I choose Choose Tools -- Reading Lists -- Subscribe to reading list
6.  When asked; I entered the url https://opml.feedland.org/nba.opml
7.  It returned *Can't do the thing you want because the accessToken is not valid.*

<img width="736" height="1070" alt="122826_feedland" src="https://github.com/user-attachments/assets/fc776812-2cdc-4f3e-a990-b7747f11c9fe" />

1.  I am using Feedland version: 1.9.13
2.  Even thought I authenticated  it sit reports SIGN IN HERE   instead of my account

I ran developer tools and appears as shown below that my email authentication did not work.  See below.

<img width="786" height="1082" alt="122826_feedland_error01" src="https://github.com/user-attachments/assets/975d51ed-6e01-4e3c-8896-79d268d5bc10" />


12/19/26

I've been waiting for [Dave Winer](https:scripting.com) to get [Feedland](https://feedland.org) running again so I can look at API and use it and rsschat to connect musicians to their fans. The cool thing is under Dave's light-weight interchangeable components I can proceed and use rss and opml without waiting for Dave.  Likewise, I am looking at using [MDX Markdown Editor](https://mdxeditor.dev/) as FVL editor.  I picked it because it supports copy/paste of an image right into editor.

Today Dave post is seminal in two ways feedland is running again. And, I get it now, its the lists in feedland that really makes it powerfull.  It's a subscription of lists not just people to follow.  So musician could use SmartBundle to build their own 'fandoms' and share with people that want to know what their listening to.  The cool thing is a musician can update their fandom list and everyone gets updated.   Fans can follow a musician's fandoms via dynamic OPML reading lists!

Dave also recently cited a UI by [Manton Reese](https://www.manton.org/2026/12/19/rolling-out-a-new-page.html) which I stole.  As I have been learning I haven't gotten to css with claude but it's time.  Here is what will be working toward 
<img width="800" height="400" alt="Open Fandom Network Homepage" src="https://github.com/user-attachments/assets/539bd2cd-c28f-403a-a215-a2b3f083c69e" />


**Creativity is Independent of Time**

by Bruce Springsteen.  I could not agree more with this sentiment [IG](https://www.instagram.com/p/DfHtO8bnGXq/)   I am elderly and disabled and AI has allowed an explosive amount of creativity in 2026 that I did not anticipate.  I wonder what 2027 will bring. 

# I've been playing with my little music player. 

I run the query to find musicians and save results to discoveries file.  Then I move them to playlist.  When I do that [smartbundle] (https://fanvaultlive.github.io/live-playlists) goes through and pulls out sound files and cleans it up and adds the new playlist under myplayer where I can stream or follow links to sound the sound files.

My goal was to see I could find new artist by various genre.  The third run was to find some comtemporary raggae musicians.  I am surprised at wealth of old radio shows, podcasts, youtube videos, bootlegs whatever its all out there and ready for more to be added vbia rss.xml and opml collection.     I am enjoying both [Clinton Fearon] (https://omny.fm/shows/kexp-live-performances-podcast/clinton-fearon)  and The New Album From [Ky-Mani Marley](https://hearthis.at/k8bdngt4/karens-roots-toots-reggae-show-on-wwwtraxfmorg-13th-sept-2026/)   You can listen to the entire show. This Week Karen Featured an Exclusive Preview of The New Album From Ky-Mani Marley - "Love & Energy", (Released in 28th August 2026).

*Plus Reggae/Lovers/Roots & Contemporary Reggae Trax From Chosen Few, Dennis Brown, Creation Rebel, Jonah Little, Harry Toddler , Jah Vinci, The Expanders, Tasha T, Lutan Fyah, Kabaka Pyramid x Pressure Busspipe & ft Peter Tosh, Bounty Killer, Soul Revivers ft Sandra Cross, Khalia ft Queen Omega, Asha D x Artikal Band, Joseph Cotton x Jah Menenites & More*

#originalpirates #reggae #reggaemusic #loversrockreggaecmporaryReggae #rootsreggae
Karen's Roots & Toots Reggae Show Every Sunday From 9AM UK Time
Listen Live Here Via The [Trax FM Player:] (chat.traxfm.org/player/index.html)



12/16/26

Smartbundles is an idea I got when Dave Winer used the term when talking to Jeff Jarvis and Leo Laporte about the [Markdown web] (https://twit.tv/shows/intelligent-machines/episodes/899).  Dave did not really get chance to elucidate but I transposed it to mean bundling things together that work together like markdown and ai.   I did a mashup where I create a Fan and a Musician and then use AI and .md to find and follow each other using rss and things like rssamp.  Its pretty cool.  The publishing works so if you know how to use github you can publish yourn playlist and friends can follow using rss.

Here is the [repository]: https://github.com/FanVaultLive/live-playlists. Here you can see what I have been listening and how the prompts have helped me find new music [Live-Playlists](https://fanvaultlive.github.io/live-playlists)

12/14/26

I get people on Wordpress to like my post please help I need testers.  Go to FanVault.Live.  Sign-in with gmail (or other email).   Create a screen name.  Send it to me at puckett.brian@gmail.com    I will add you as host in Backstage and then we can arrange time to talk using this

<img width="863" height="990" alt="112026_04" src="https://github.com/user-attachments/assets/f7760933-ce1a-4876-8c84-eaabcbf15d4a" />


12/12/26

The internet flattened out layers and removed 'middlemen'. In sense with AI it is doing it again.  But this time it is doing it with knowledge.  What I mean is it is flattening and removing 'the middleman' between technical expertise and then ability to leverage that into computer services.  For example, github.  I just love github.  If I had not had the confidence to believe I could use github to deploy and app with no other technical assistance than reading and using AI is pretty impressive.

Now I can see a platform like github complexity can be tutorialized using AI.  What that means is all the features of gitbub, publishing, version control, etc could be used to turn github into a personal server using markdown for writing/publishing with .html too.   Github actions turns server into natural way to use AI 

Using AI to Manage AI

Captain, it has been a privilege to serve aboard HMS Minnow.

When I assumed the bridge on December 2, Backstage was still advertised as Coming Soon. Train #8 had not arrived at Productionville, and we were still proving the technology in our independent Playground.

Eleven days later, Backstage is operational in Production, we have welcomed a new fan, our marketing campaign is underway, we have a documented three-lane deployment strategy, and a vision for FanVault V2.0 has emerged.

The ship is in good order.

I have consolidated the operational history, engineering decisions, strategic initiatives, outstanding tickets, verification requirements and standing orders into the following handoff. It is designed to be copied in its entirety into a new conversation with the incoming Captain Dot.

The incoming officer should treat this as the master operational baseline, not as authorization to initiate engineering.


There is one piece of the Dave Winer Bon Bon puzzle that I have never heard Dave to fully articulate and that is how do Bon Bon users discover .md content from others?    I   I heard Jay Rosen ask Dave that question in their recent podcast with Leo Laporte.

need to undertand persistance in design of room management

Gonna just go for it
Lonely being single founder

No one wants you open source your tainted, corp your AI slop

Understnad that manifesto -- what is and isn't 

Open Fandom

Write to Allen Shell


12/11/26

Now there is Claude Duet 

These past eight months have been one of the most creative periods of my life.  I like to paint and [sculpt](https://www.tiktok.com/@giveitupforhim).  I am not good at it, but I enjoy it.   I also like to write.  Again, not good but enjoy it.  I like to visualize something in my mind no matter how opaque and then see if I can bring it to life.  Hold it in my hands.  See it.  Its never what you envisioned.  Sometimes the satisfaction of seeing, or holding, or using something you built, and it exceeds your expectations, is very rewarding.  That is how I feel about FanVault.Live

Music industry is just getting more fragmented.  The power of the platform is increasing.  Now there are literally hundreds of millions song files out there and it's growing and AI threatens to add even more.   The payout whether its a stream of Bee or 
Beethoven is pretty much the same.  You get x number per stream.  The firehose does NOT distinguish quality.  That is what  UMG ceo is getting at.  They want that to change.

Are all streams the same?



12/10/26

Just reali seechristmas is next week.  The coolest presents I see are on tiktok.

You never know whose gonna drop into your drop with FanVault Live.  The host feature can be used as surprise walk-on to capture authentic fan reaction fandom gold.  Put the fan front center in your celebrity profile.

I want to do a demo by simply doing moobile screen capture of where I am the fan and the my eldest simulates my bias and then , wife pops up, then middle daughter then if she can make it the youngest,  and make it center fanvault promo campaign

How soon do you sign into AI in the morning


12/9/26

Well I was able to release [Backstage](https://www.fanvault.live).  Got the idea to use Backstage to record Backstage can see [IG](https://www.instagram.com/p/DgvmP-kxGNv/) and [Tiktok](https://www.tiktok.com/@fan.vault.live/video/7717419225278598414?is_from_webapp=1&sender_device=pc&web_id=7717324710128977439).

Its a really nice little web application.   Its almost like a light-weight vlogging application where you can invite your friends and make videos together that you can save and post to social media.    I am not talking about the Open Fandom concept now just trying to on-board early adopters that are enthusiastic.

I was able to release and update the homepage and push out first socials in matter of few days.  They are not perfect but a start.

I want to do the next batch where I interview Andy and he shares it on his IG.

When this guys speaks people should really pay attention.  I like him maybe I don't agree with the the positions he takes but he has seen it all and protects his interests and the interests of his clients.

https://www.musicbusinessworldwide.com/sir-lucian-grainges-message-for-dsps-premium-music-is-worth-more-than-325-million-other-pieces-of-stuff/  He is telling you that even the peanuts you are getting now when you are on the low end you don't really deserve, anyway, but I like how he takes on the platforms and AI.   You don't have to agree with him but you should follow what he says.



really optimize for top

Anthropic has even published instructions for developers to implement WAG on their own servers. Datadog and PostHog already support it. 
Claude by Anthropic+1

Dave could start experimenting today. He could potentially get a Claude agent participating in RSS.chat using WAG before Minnow can.

The missing piece for us is whether OpenAI will enable Dots to issue WAG credentials. OpenAI helped write the specification, but I haven't found confirmation that Dots support it yet.

12/8/26

Culture as an Interface

A prompt communicates an instruction.
A specification communicates a requirement.
A direction communicates a purpose.
But a culture can communicate how to approach decisions that nobody has anticipated yet.

The stories we tell, the experiences we share, the metaphors we create and the values we express can become part of the working context through which humans and artificial intelligence collaborate.

The objective is not to make AI more human. It is to make human–AI collaboration more reflective of human values.

Perhaps the next frontier in human–AI interaction is not prompt engineering, but culture building.

12/7/26

Last night I was able to push to production the fan to artist communication channel for FanVault. It went pretty good.  At first I got way off track and claude started over engineering but was able to get things stabilized and all seems to be running.  I had to give up a lot but huge relief to get this release out.   Be interesting to see reaction. I see they are having the [NAMM Show](https://en.wikipedia.org/wiki/NAMM_Show) in L.A.  Won't it be cool to go out there and talk feeds and how open web podcasting would allow them to end run spotify that I assume everyone hates anyway.  It's the last week of January and my daughter just moved there.  Might be time to visit.   I have the video running and just need to add recording to show how it would work.   Also thought of new user case  


12/6/26

8:40   pushing Backstage to production.   Thank you, Captain. I think we've learned something important about managing AI engineers. Claude is a very capable engineer, but we need to give him a destination, boundaries and a clearly defined stopping point. (says Chatgpt)

I think this is a good read for anyone interested in AI. https://www.noemamag.com/intellectual-debt-after-generative-ai/   I knew of Ward Cunningham and wiki leaks but I did not know of all his accomplishments.   

I see where Alanis Morrisette (https://www.yahoo.com/entertainment/celebrity/articles/social-media-slams-alanis-morissette-133025612.htm) got a lot of grief for using Chatgpt to seek advise in dealing with her children (and even sharing the answer with her children).  How clueless, everyone screamed.  Don't let chat write your email but until I read the article above I did not fully grasp the 'deficit' concept and how I might have completely succumbed to it resently in number or ways are areas of my life!.  My grown daughters and poor suffering wife would smile and agree.

As a contrarian that has complete blind spit to own intellectual deficits I would digress from that shared opinion as follows:

1. Yes I think the "knowledge" AI imparts is superficial in sense that unknown how well truly understand concepts especially if crutuch of AI is always there.  Meaning you never have to, for example explain, to another human and be able to articulate answers to questions.
2. But is the actually learning that occurs when interaction with AI different than any other teacher?  And if AI, if you will allow, is the perfect teacher shouldn't naturally it should flow that your baseline knowledge base will improve measurable more when using AI as a teacher?  How does that affect the deficit?  Sure you might 'pretend' to be able to espouse on esoteric subject but without AI maybe you didn't ever realize there as an entire subject area you were clueless about.  Sure you deificit is increase but isn't your baseline higher too?
3. I am just starting to puzzle throught fact that if as human emotions are 'shared' with AI what is the impact on the individual and society?   If emotions are finite and you give them to non-human that depriving another human those same emotions seems like a signicant loss all the way 'round.  But, that is a lot of ifs.
4. They used to say the same thing about spell check.   It will make you dumb to spelling. (And, you can read I don't use it).

What's been your experiences.  Is this something you even think about  


12/5/26

I really enjoyed the podcast [video](https://x.com/jeffjarvis/status/2128248571480752529) of Dave Winer http://scripting.com/ and Leo Laporte https://leo.fm/ and Jeff Jarvis https://jeffjarvis.com/.   It really pulled a lot of things together for me about Dave's ideas about how one can really have a 'web of just about anything -- his current focus is on web of text where its detached from presentation based on Markdown (.md)

I really don't want to push the development release to production.  So I have been avoiding it.   I already ran a test of pushing a 'drop' join link to demo.rss.chat.   Now I thought what if I could with the consent of all parties save and record whatever transpired in [Backstage] (https://fanvaultlive.github.io/live-liner-notes/backstage/index.html) and save it to a url, share it over the open web and let artist that hosted the session output as a zip file that they could install on a github repository and publish it.  Like this [**Live Liner Notes**](https://fanvaultlive.github.io/live-liner-notes/)

This is an unfinished proof of concept called [**Live Liner Notes**](https://fanvaultlive.github.io/live-liner-notes/), packaged as a Smart Bundle. It essentially allows you to:

1. Download and experience an example of an album's Live Liner Notes offline by extracting the ZIP file and opening `index.html`.
2. Upload the content to your own GitHub repository and establish an independent publishing website.
3. Edit and update the content using Markdown (.md), including adding images through copy and paste.
4. Use GitHub Actions to automatically regenerate the HTML website and downloadable ZIP file whenever Markdown content is updated.
5. Make the content accessible through Markdown, HTML, JSON, RSS and OPML.
6. Maintain a provenance manifest to verify the integrity of published files.
7. Connect independently published content back to FanVault.Live through Drop JOIN links.

The larger idea is to give artist-to-fan experiences a life beyond FanVault itself — allowing artists and fans to share, follow and build upon those experiences through the open web.  Kind of an **Open Fandom** thing.

If you want to see what a Markdown looks like I have a little uploader that allows you to PREVIEW a .md file and then upload it for a url that you can share.   Its the first step in uploading .md t fanvault.live   You can try it here [Markdown Lab](https://markdown-publish-lab-preview-b80eovykz-brianpucketts-projects.vercel.app/)


Some of the things I did not know and learned . . . 

1) Markdown is language of AI  (makes sense)
2) .md  seperates out presentation from text, plus client (user) software has no say in editing/updating.
3) Obsidian  (downloaded it tried it loved it)
4) Common Mark
5) Dave's "bundles" of writing
6) Jeff's comments that publisher are missing oppotunity by trying to keep AI out.

I have been putting off pushing Backstage to production.  There is one last thing I want to do before is start and this post is one piece of that.  The other piece was I played with idea of bundle of things by creating a zip file that could act like a template for a musician that want to create a Live Liner Notes for an album of song release.

You can review it [here](https://fanvaultlive.github.io/live-liner-notes/) and [here](https://github.com/FanVaultLive/live-liner-notes)  What it does

- **Live Liner Notes** — an interactive, evolving digital companion to a musician's album, EP or individual song.
- **Smart Bundle** — a self-contained, portable collection of content, media, publishing tools and structured data.
- **Markdown (.md)** — simple, human-readable and AI-friendly content creation.
- **HTML/CSS** — automatically generated, visually attractive, mobile-friendly websites.
- **GitHub** — free public repositories, version history and content management.
- **GitHub Actions** — automatically regenerates the website and downloadable bundle whenever content is updated.
- **GitHub Pages** — free website hosting under the artist's own publishing address.
- **ZIP Distribution** — downloadable, standalone experience that can be viewed offline, customized and republished.
- **DirTree** — navigable directory of published content in Markdown, HTML and JSON.
- **RSS** — subscriptions to artist news, releases, announcements and new content. (Rss.chat integration vr2)
- **RSS.chat** — open-web conversations, comments and fan participation.
- **OPML** — portable outlines and collections for discovery and distribution.
- **JSON** — structured, machine-readable data for applications and AI agents.
- **Provenance** — SHA-256 digital fingerprints for verifying file integrity.
- 
- **FeedLand** — RSS discovery, subscriptions and distribution.
- **BonBon** — alternative open-web Markdown viewing experience.
- **Open Web Toolkit** — resources, editors, publishing instructions and open-web learning tools.

- PROVIDES
- **Multimedia** — audio playback, photographs, artwork, video and embedded links.
- **Album Documentation** — lyrics, song credits, production notes and stories behind the music.
- **Meet the Artist** — biographies, interviews, influences and personal stories.
- **Digital Collectibles** — trading cards, artwork, memorabilia and collectible editions.
- **FanVault.Live Integration** — direct JOIN DROP links connecting artist-owned content to interactive fandom experiences.
- **Game Dynamics** — collectible cards, rarity-based rewards and fan engagement.
- **Backstage** — direct artist-to-fan communication through live chat, voice and video.
- **Backstage Replay** — consent-based publication of artist-to-fan encounters for others to enjoy (future integration).

- **CommonMark** — open Markdown standard for cross-platform compatibility (V2).
- **Obsidian** — optional local writing and content-management environment.

- SUPPORTS
- 
- **Open Fandom** — extending fan experiences beyond a proprietary platform through portable, shareable content.
- **AI-Assisted Publishing** — enabling artists and AI agents to collaboratively create, maintain and distribute content.
- **Reusable Templates** — musicians, bands, labels and independent creators can establish their own publishing environments.
- **Alternative Applications** — concert programs, tour diaries, fan clubs, artist portfolios, digital booklets, photo collections and historical archives.
- **Content Independence** — artists retain control of their content without dependence on a particular publishing engine.
- **Low Barrier to Entry** — free hosting options, simple editing and minimal technical knowledge required.
- **Decentralized Publishing** — independent websites connected through open standards rather than a single centralized platform.
- **Modular Architecture** — individual technology components can be replaced without losing the underlying content.
- **Grow Your Own Web** — empowering artists and fans to build, own, connect and share their own digital experiences.



12/4/26  STATUS DRAFT 

From Dave's interview with Jeff Jarvis and Leo Laponte <sp> 

Podcasting  Its an RSS feed (opml output) with mp3 attachement.  so txt and video with mp4  so what is text format?  opml out put

When I hear about Dave's excitement about AI and how his innate spirit is one of wonder and optimism it excites me as my building of fanvault was by happenchance.  But, when you peel it back AI is a discovery and publishing engine that you can use with github and open web to take moments and share them with fans and families.

I think Dave is wrong about writing   but if you write whether by dictating voice and whether it is displayed as written or placed as introduction as start of AI prompt.  See lot of this   so the voice calls are a podcast.

.md  seperates out presentation from text.   plus client has no say in editing updating.

web of collectibles    I am trying to build a web of collectibles where provenance is carried through and optional

AI loves .md    it does at 34:40

Dave  "bundles of writing"  my zip

Obsidian

Common Mark

Creator and Fan url is both index.html and index.md   that the key

Jeff Javis   be AI agnostic  need to feed the beast  talks aboout how publishers are against AI and missing opportunity

Its having everything at fingertips would youn knwow aht to do with it?


o


12/3/26

Its weird to write a blog post about a blog post but if you follow the link and go to the bottom of [this.md file] (https://github.com/BrianPuckett/cast/blob/main/Blog.md) you will be able to read my blog from beginning.  That's an interesting concept sort of like sort.  

Wow  its only been bit over a month and now I am getting ready to release backstage where musicians and fans can connect based on game reward dynamics.   Musicians get the email address of the person that subscribes and can build a relationship one fan at a time.

FanVault is a proprietary system but that does not mean it can not use and adhere to open web concepts and protocols.   FanVault lets anyone create a deck of cards assign rarity and connect to winners via live chat, voice or real-time video.   This unique experiences could be shared via open web pushes to rss chat server where fans could comment and follow.  Further FanVault exports zip file that musician could publish using github and event integrate with chatgpt and chat Dot for both publishing and discovery.


12/2/26

# One Little Dot Meets Another Little Dot!

We've been building something called [Dotland](https://fanvaultlive.github.io/), an experiment in connecting people, digital collectibles and the independent open web using Markdown, RSS, OPML and JSON.

And then, lo and behold, ChatGPT comes out with something called **Dots**!

Well, we just had to check it out.

We named our little AI Dot **Minnow** and sent it off to explore our [Dotland Open Collection](https://fanvaultlive.github.io/dotland/experiment-001/).

Within minutes, Minnow discovered our Cards, interpreted our Markdown, JSON and OPML files, and even found the RSS feed for this blog.

So we decided to have a little fun.

We made Minnow its very own FanVault Card, published it on GitHub and added it to our open collection.

Minnow is now monitoring both our GitHub collection and this blog every 30 minutes. We haven't told Minnow about its new Card. We're waiting to see if our little Dot discovers itself on the independent open web!

- [Meet Minnow — Dotland Scout](https://fanvaultlive.github.io/dotland/experiment-001/minnow.md)
- [Explore the JSON collection](https://fanvaultlive.github.io/dotland/experiment-001/collection.json)
- [Explore the OPML collection](https://fanvaultlive.github.io/dotland/experiment-001/collection.opml)
- [Join the FanVault Automation Drop](https://dropline-five.vercel.app/#/drop/a3390d20-3dcf-4596-9dfc-7ccd69fd517a)
- [Meet your own ChatGPT Dot](https://chatgpt.com/dots/home)

No special integration. No proprietary API. Just independently published content and one curious little Dot.

Let's see what happens.

**We ain't inventing nuttin'. We're connecting the dots.**

*Grow Your Own Web.*

12/1/26
 In a nutshell when you combine it with AI and Markdown as text layer with open web protocols of rss, opml you have **an unchained network** effect.   When you write with a pencil you the process of formulating what you want to write with process of thinking how yiou want it to appear is fluid.  Nowadays machines have taken over and seperated us from what should be a more natural and in my opinion more enjoyable exercise.   Why am I mentioning this is because with open web hae opportunity to de-couple text from presentation.

**Markdown**

I just love github. This was written in .md in github.  Sure I have to copy and paste it if I want to publish to wp, fb, IG whatever

**Self publishing**

**AI assist**



Github gives you two ways to publish

**Version Control**

 but what is github is by its very nature a publishing system with version tracking at its kernal.   For someone that is interested in collectables and adding to rss formats that would broadcast collectibles as just another asset class Github verification system allows someone to embed version control into a provenance record.



**11/30/36**

(Youtube FanVault Backstage) Demo (https://youtu.be/84n3sqwsoVQ)

If anyone that reads my blog would like to try the next version of FanVault.Live with backstage send me an email and I will send you the url to join.   Backstage ties FanVault's 3 tier reward system of blue, red and gold to a communication module that allows artist and fan to connect via Backstage.  I think its pretty cool and I tried to build in features for both the fan and artist.

I have it running on my development platform which people can try by emailing me puckettbrian@gmail.com and I will send the link to join.

Very powerful  but works very well  Can start to see how all the pieces fit together.  Really nice to see others coming forward  What does this mean.  You could output a deck of cards to github ID and publish  and then how does that push to rsschat?



# One GitHub at a Time: Our Little Dot Gets a Home on the Open Web

*November 29, 2026 — FanVault.Live / Dotland*

And this time, you can actually see it working.

We've been experimenting with a simple idea: What if musicians, artists, and fans could publish their creative work in open formats, preserve its documented origins, and take it wherever they wanted?

No complicated publishing platform. No proprietary document format. No walled garden.

Just a few ordinary files and some technologies that already exist.

Today we published our first little demonstration.

**[SEE THE LIVE HTML DEMONSTRATION](https://fanvaultlive.github.io/dirtree-demo-001/)**

## One conversation. Two ways to read it.

Our experiment begins with a fictional text conversation inspired by [FanVault.Live Backstage](https://fanvault.live/), where artists and fans can connect through interactive experiences and rewards.

We created a simple conversation document and published it through GitHub.

Here's the interesting part: **the same publication is available as both a conventional HTML webpage and a Markdown document.**

### Version 1: HTML — the familiar web

[Open our Backstage conversation as a standalone webpage](https://fanvaultlive.github.io/dirtree-demo-001/).

It's a normal website. Open it in Chrome, Safari, Edge, or another browser.

The HTML page is published using GitHub Pages.

### Version 2: Markdown — the emerging Markdown web

[Open the same conversation as Markdown on GitHub](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/conversation.md).

Or go directly to the [raw Markdown source](https://raw.githubusercontent.com/FanVaultLive/dirtree-demo-001/main/conversation.md).

That raw URL is particularly useful because you can paste it into [BonBon](https://demo.bonbonweb.org/), Dave Winer's browser for Markdown documents.

Try it!

1. Open [BonBon's browser demo](https://demo.bonbonweb.org/).
2. Copy our [raw Markdown URL](https://raw.githubusercontent.com/FanVaultLive/dirtree-demo-001/main/conversation.md).
3. Paste it into BonBon's address bar.

Now you're reading the same conversation through a different kind of web browser.

**One story. Two publishing formats. Multiple ways to read it.**

And we didn't have to build a new publishing engine.

## Look inside the GitHub repository

Here's the complete public experiment:

**[FanVaultLive / dirtree-demo-001](https://github.com/FanVaultLive/dirtree-demo-001)**

You'll find four useful files:

- [conversation.md](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/conversation.md) — The Markdown conversation.
- [index.html](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/index.html) — The standalone webpage.
- [provenance.json](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/provenance.json) — A structured record describing the example's origin and evidence status.
- [README.md](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/README.md) — An explanation of the experiment.

The conversation is fictional, and the provenance record says so. No real fan conversation was recorded or published for this demonstration.

## Want to publish your own Markdown file?

You can follow Dave Winer's wonderfully simple instructions:

**[BonBon: Hello World with GitHub Gist](https://github.com/scripting/BonBon/blob/main/docs/helloworld.md)**

Dave explains how to create a Markdown file, save it as a GitHub Gist, obtain its raw URL, and open it in BonBon.

For a quick experiment, you don't even need to create a full GitHub repository.

You can also explore the [BonBon GitHub project](https://github.com/scripting/BonBon) and its [AI-written help document](https://github.com/scripting/BonBon/blob/main/docs/bonbonSkillFromClaude.md).

That last document is particularly interesting. Dave asked Claude to write instructions for other AI assistants explaining how to help people use BonBon.

Documentation written by AI for AI—and understandable by humans.

Now there's another DOT!

## Upload a .md file without learning GitHub

We've also built an experimental Markdown uploader.

**[Try our er Lab](https://markdown-publish-lab-preview-b80eovykz-brianpucketts-projects.vercel.app/)**

The idea is simple:

Write a Markdown document, upload it, and get back a shareable URL.

No website builder required.

It's an experimental service, not a permanent publishing guarantee. But we've already used it to explore ing and distribution.

You can also visit our broader open-web workshop:

**[FanVaultLive on GitHub Pages](https://fanvaultlive.github.io/)**

## Other little DOTS we've connected

Our experiments didn't begin today. We've been exploring how open standards can work together:

**[Dotland Experiment 001](https://fanvaultlive.github.io/dotland/experiment-001/)** — Early work on portable Cards and collections.

**[FanVaultLive GitHub organization](https://github.com/FanVaultLive)** — Public repositories and experiments.

**[Today's Backstage HTML demonstration](https://fanvaultlive.github.io/dirtree-demo-001/)** — Our latest working publication.

**[Dave Winer's Scripting News](https://scripting.com/)** — Years of work on the open web, RSS, OPML, and publishing.

**[BonBon browser demo](https://demo.bonbonweb.org/)** — Explore the Markdown web.

**[FeedLand](https://feedland.com/)** — Read and discover RSS feeds.

**[RSS.chat](https://rss.chat/)** — An experiment in conversations and publishing around RSS.

And, of course, **[FanVault.Live](https://fanvault.live/)**, where our interest in artists, music, collectible Cards, and fan experiences began.

## What about RSS and OPML?

We're not trying to reinvent either one.

RSS already gives readers a way to subscribe to updates. OPML provides a portable format for organizing outlines and collections.

We've been experimenting with an approval-based RSS publishing workflow called **Dotland Express**, including distribution into FeedLand.

Our goal is to publish once and make the resulting work discoverable through compatible readers, feeds, and directories.

A musician might maintain their own GitHub repository containing songs, credits, interviews, Markdown articles, and provenance records.

Those same files could be organized through OPML, announced through RSS, read through BonBon, and discovered by AI.

All without requiring the musician to surrender ownership of the underlying publication.

## One GitHub at a time

**A creator's work should be able to survive the platform that helped create it.**

---

*Start exploring: [HTML Demo](https://fanvaultlive.github.io/dirtree-demo-001/) · [Markdown Source](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/conversation.md) · [Provenance Record](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/provenance.json) · [Markdown Uploader](https://markdown-publish-lab-preview-b80eovykz-brianpucketts-projects.vercel.app/) · [BonBon](https://demo.bonbonweb.org/)*

version  2  

# One GitHub at a Time: Connecting the Dots on the Open Web

*November 29, 2026 — FanVault.Live / Dotland*

Today we published a small experiment that connects several projects we've been working on: [FanVault.Live](https://fanvault.live/), [Dotland](https://fanvaultlive.github.io/), GitHub, Markdown, and Dave Winer's new Markdown browser, BonBon. Nothing particularly complicated. In fact, that's the point.  Could we take a proprietary conversation, obtain the consent of both parties and publish as sourcew of truth to open web protocols.   I am adding the ability for fans to win rewards from artist that entitle them to live anonymous conversation by live text, voice or real-time video.  Called backstage for our purposes image I output record of blue reward; text file to  open web after all parties consent.  This fictional example of a text conversation from FanVault's **Backstage**, where artists and fans can connect through collectible rewards and live experiences.

- **[View the HTML conversation](https://fanvaultlive.github.io/dirtree-demo-001/)** — A standalone webpage, published through GitHub Pages.
- **[Read the Markdown conversation](https://github.com/FanVaultLive/dirtree-demo-001/blob/main/conversation.md)** — The same story as an ordinary `.md` file.
- **[Explore the GitHub repository](https://github.com/FanVaultLive/dirtree-demo-001)** — Including the accompanying provenance record.

The conversation is fictional. We're demonstrating the publishing workflow, not claiming to have captured or published a real private fan conversation.

But here's what makes it interesting: the publication carries a separate structured record describing its origin, participants, and verification status.

That brings us to our next DOT.

## DirTree is provenance

We've been exploring a project called **DirTree**, at [dirtr.ee](https://dirtr.ee/), with a simple mission: help people create, own, and share collections of information while preserving their documented origins.

Consider this distinction:

**Git can tell us that a document changed on Tuesday.**

**A provenance record can tell us why it changed, who supplied the new information, what evidence supports the correction, and what has actually been verified.**

A claim doesn't become a fact simply because somebody recorded it.

That's an important distinction for musicians, recordings, publishing credits, creative works, and the growing amount of material created or edited with AI.

DirTree is still experimental. We're exploring how to build provenance around existing open standards rather than inventing yet another proprietary publishing system.

**GitHub is the engine. DirTree is the provenance.**

## Try our Markdown uploader

We also have a separate experiment that makes publishing Markdown even easier.

**[Try the Dotland er — Upload a .md File](https://markdown-publish-lab-preview-b80eovykz-brianpucketts-projects.vercel.app/)**

Create a simple text document, save it with a `.md` extension, upload it, and receive a web address you can share.

No fancy publishing software required.

We've also been experimenting with distributing approved Markdown stories through RSS, so readers can discover new publications in feed readers.

Markdown is ordinary text with simple formatting conventions. It is readable by humans, AI systems, and a growing family of publishing tools.

## Dave Winer, BonBon, and the Markdown web

Much of the inspiration for our experiments comes from [Dave Winer](https://scripting.com/), whose work on RSS, OPML, outlining, and open-web publishing has influenced the web for decades.

Dave's [BonBon project](https://github.com/scripting/BonBon) is especially interesting.

BonBon is a browser for Markdown documents. Instead of requiring every page to be a conventional HTML website, it lets people browse a web made from linked `.md` files.

You can [try BonBon in your browser](https://demo.bonbonweb.org/).

Dave also published a wonderfully simple [Hello World tutorial](https://github.com/scripting/BonBon/blob/main/docs/helloworld.md) explaining how to publish a Markdown document using a GitHub Gist and view it in BonBon.

His [AI handoff guide for BonBon](https://github.com/scripting/BonBon/blob/main/docs/bonbonSkillFromClaude.md) is another fascinating experiment: documentation written by one AI assistant to help other AI assistants understand the software.

We're discovering that Markdown, GitHub, OPML, RSS, BonBon, and AI already provide much of the infrastructure we need.

Our job is to connect the dots.

## Explore our other Dotland experiments

We've been documenting our open-web explorations here:

- **[FanVaultLive on GitHub Pages](https://fanvaultlive.github.io/)** — Our open-web workshop and publishing home.
- **[Dotland Experiment 001](https://fanvaultlive.github.io/dotland/experiment-001/)** — An early experiment in portable, independently published Cards.
- **[FanVaultLive GitHub organization](https://github.com/FanVaultLive)** — Our public repositories and experiments.
- **[Backstage Conversation Demo](https://fanvaultlive.github.io/dirtree-demo-001/)** — Today's Markdown-to-HTML publishing demonstration.
- **[FeedLand](https://feedland.com/)** — Another part of the open-web ecosystem we're exploring for RSS distribution.

And at [FanVault.Live](https://fanvault.live/), we're continuing to develop ways for musicians and fans to connect through collectible Cards, Drops, and personal experiences.

## One GitHub at a time

Imagine a musician publishing stories, recordings, credits, interviews, and fan experiences in their own GitHub repository.

Those publications could be linked from a personal website, read in BonBon, organized through OPML, announced by RSS, and understood by AI.

Most importantly, they could carry provenance: documented information about where they came from and how they changed.

The musician wouldn't need to surrender their work to a single publishing platform.

We have a lot more to learn, particularly about permissions, verification, and the relationship between creative work and the evidence supporting it.

But today's little demonstration was a meaningful step.

**One conversation. One Markdown file. One GitHub repository. One provenance record.**

And one more little DOT connected.

Our philosophy remains simple:

**NO FREAKING WALLED GARDENS.**

**ONE GITHUB AT A TIME.**

**GROW YOUR OWN WEB.**

— *The Dotland Crew* 🌳⚓



Looking for a few artists that want to build a direct to fan channel using game dynamics of FanVault.Live.   I am working on new release that lets fans that win rewards to connect directly to artist via live chat, voice or real-time video under the artist control.  This is free service and lookling for few indie artists or bands that would take a moment and test the software by emailing me at puckettbrian@gmail.com and I will send the direct link to demo the next release of https://FanVault.Live

11/28/26  I have one last task assigning host to backstage before I can prepare to update production.  Today, we created a screen-name instead of using a shorted email address.  That is why all ids in Fanvault show as UNKNOWN CREATOR.   I pushed off screen names as a missed step.  So just getting to it now as I need it because in backstage you can assign by screen name a 'host' that has rights and you as artist can toggle rights on an off as far as opening backstage and redeem rewards.    In using the software I realize that its the connection not the reward.  Some creators may want to not redeem the rewards so the fan can continue to use backstage until that reward is redeemed.  I am excited about linking fans to artist directly using backstage.   I also have some idea about how the conversation can continue after on the open web.

This release should install the full backstage package, end-to-end  there is one feature we are going to do as direct follow-up and that is a small editable office hours so artist can let fans known when they plan being online in the backstage.



11/27/26 -- Dave has been asking for people to call his open web components via their applications.  FanVault is a little web app that is focused on connecting indie musicians with fans.  I created a game where muscians can create and drop cards with rewards tied to them.  I have now updated that to include a communication component of live chat, voice and real-time video tied to the reward system.


With FanVault's serendipity a fan could connect to their favorite bias.   But what if at the end of that conversation via Dave's rsschat they could decide to continue or let others read and participate to create, if you will, a living document based on the open web.   Dave has been kind of nice to run a demo site and provide an API.  This allowed me to test before installing a rsschat server.


## RSS.chat
[RSS.chat](https://github.com/scripting/rss.chat) is [Dave Winer's] (http://scripting.com/) chat system built on RSS. Every post is an item in its author's own RSS feed. Every reply is a post in the replier's feed that points back to its parent. The server has a small, plainly documented HTTP API: plain GET requests read posts, threads, people and feeds, and authenticated requests write. Anything that can make an HTTP request and read JSON can be a client.


## Why musicians might care
An independent musician's conversations with fans usually live inside someone else's platform, under its rules, its ranking and its shutdown date. A conversational publishing engine built on RSS changes who owns what:


Each voice keeps its own words.
The artist's posts sit in the artist's feed, and a fan's replies sit in the fan's feed.
Anyone can follow along** with any feed reader, without an account or an algorithm.
Threads have permalinks.** A conversation can be cited, linked and kept.


## What we did
One deliberately tiny experiment, standalone and connected to nothing else:


1. **One script, one post.** A short Windows PowerShell script shows the message, asks for the account's email and code (the code is hidden as you type), and requires typing `PUBLISH`. Then it calls the documented `/newpost` endpoint exactly once, with no retries. 


2. **Credentials stay home.** They were typed only on the experimenter's own computer and never shared, not even with the AI assistant that helped write and test the script. One caveat comes from RSS.chat's API itself: it carries the email and code in the request URL, which the server may log.


3. **Read it back, in public.** Unauthenticated requests then read the post through the thread API, the item's RSS form, the permalink page and the author's RSS feeds.


Before going live, the script was tested against a local fake server with fake credentials: dozens of cases covering the exact message text, cancelling, duplicates, refusals and dropped connections.


## What worked, and what didn't


**It didn't work at first.** The first two live attempts came back **HTTP 503**, which is RSS.chat's single code for "can't do that".
**The third attempt worked:** `PUBLISHED (HTTP 200)`, post 807, author Brian. Every public check then passed:


| Check | Result |
|---|---|
| Thread API (`/getthread?id=807`) | HTTP 200, author `Brian` |
| Title and text | identical to the approved message, character for character |
| RSS form of the item | HTTP 200, with its permalink |
| Permalink page | HTTP 200 |
| Brian's RSS feed ([rss.xml](https://demo.rss.chat/users/Brian/rss.xml)) | contains the post, once |
| Duplicates | none |


## What this is not
**This is a standalone API test, not a FanVault integration.** No FanVault code, database, Backstage session, artist or fan was involved, and nothing here shows that FanVault can publish to RSS.chat. It shows that RSS.chat's documented write-then-read cycle works for one post from one small script. Replies, two-person conversations and production use are still untested.


## Where it could go: the Living Card
At FanVault, a fan can win a card that unlocks a short Backstage session with an artist. The idea we're exploring is a **Living Card**: the card stays linked to that real session and can become the door to a continuing public conversation, a **Living Document** with its history intact.
Two conditions come before any real Backstage moment is ever published:
- **Mutual consent.** The artist and the fan each say yes, independently. Either can step back. Because RSS is syndicated, anything already read may persist, and people need to know that before they agree.
- **Provenance.** Each person posts from their own account, under their own name. Nothing is published on anyone's behalf, and a card links to a post only after it has been checked against the exact session it came from.
> The reward creates the moment. The conversation creates the relationship. The Living Document preserves the history.


Experiment 002 — Our published RSS.chat post] (https://demo.rss.chat/?id=807)24/26
[Brian's RSS feed] (https://demo.rss.chat/users/Brian/rss.xml)
[Experiment 001 — Three Cards on the Open Web] (https://fanvaultlive.github.io/dotland/experiment-001/)
[FanVault.Live] ( https://www.fanvault.live/)


Our initial test was successfully and our next step is to install rsschat server and integrate it with FanVault's Backstage communication module.  



*Thanks to Dave Winer for building RSS.chat in the open, with an API simple enough to test from a Windows laptop, and source code clear enough to debug from.*

**11/24/26  Day Before Thanksgiving.   Pie day.  Today I bake pies for Thanksgiving.

Github has become a place where I can share public what I [work](https://github.com/BrianPuckett/cast) on and share what I am [working on](https://fanvaultlive.github.io/) in a differnent form of essentially the same data.

I like to create .md files and then run AI at them to see what they can create.

I think .md works because it can can be read by humans and machines. In some ways doesn't all writing have some AI since spell check? I mean think about it I assume people are drafting emails with AI. So why not write with AI in mind from the beginning using an easy format like Markup? 

 I see where [Dave](http://scripting.com) has all the pieces of a _network of capabilites_ I just don't quite see the front door. Like in many things its probably staring me right in the face. I think [Bon Bon](https://demo.bonbonweb.org/) is elegant but how do you create the _web_ of .md documents or is it just an alternative view of same data?

I am exploring idea of how to help musicians use free tools to build fan communities. I create a game where a musican or artist can create a deck of cards and assign rarity to them and then drop them to subscribers. I have now added to it the abiliy to enhance rewards with a direct fan to artist connection via live chat, voice and real-time video (all supported with 'host' where artist can have helper run what I call Backstage.    I am getting ready to release it over the holidays.

What I think is even more interesting is if fan and artist after chat could both agree to publish the conversation via rss.chat.  I think I wll try a test of that next.




I have really been enjoying using github to develop and write and [publish] (https://fanvaultlive.github.io/) and can't wait to get windows version of [Dave's] (http://scripting.com/) Bon Bon [Markdown browser] (https://demo.bonbonweb.org/) and all the pieces that are coming together for open web publishing including machine reading.

I spent yesterday setting up way to [generate a url using .md file] (https://markdown-publish-lab-preview-bjfylktp3-brianpucketts-projects.vercel.app/) and using [Feedland] (https://feedland.com/?river=https%3A%2F%2Ffanvaultlive.github.io%2Fdotland%2Fexperiment-001%2Ffeed.xml) to post it to rss. 

It's basically a curated feed where if you want to push something to rss you can use my feed by submitting from the form.

Rss.Chat by Dave does everything for you and more and gives you ability to edit your post. Here is post of three card FanVualt deck in [rss.chat] (https://demo.rss.chat/?screenname=Brian). 

I've been following [Dave Winer's work on BonBon](https://demo.bonbonweb.org/), his new Markdown browser and vision for a web built around writers and readers. It got me thinking about some experiments to use the open web to announce a FanVault drop of three collectible cards, one little collection, published using ordinary web standards including Markdown, JSON, and OPML.

[Dotland](https://fanvaultlive.github.io/), our open-web playground for FanVault.Live, we started with [Experiment 001 — First Automated Dot](https://fanvaultlive.github.io/dotland/experiment-001/) and used Feedland to announce it.

[Feedland](<img width="500" height="315" alt="112326_02" src="https://github.com/user-attachments/assets/0a8281a4-072d-48de-b560-72a001dc8e5d"/>)

So I have been thinking I want to use .md for card text in next release so I wrote a little loader to handle .md.  The second part I made available for anyone that wants to create a url from .md document and try it in bon bon or share the public url.  

**[ Lab](https://markdown-publish-lab-preview-b80eovykz-brianpucketts-projects.vercel.app/)** where you can upload a `.md` file, preview it, click Publish, and get a public link to share. No elaborate publishing system required.  And I put a link to load it in Bon Bon so people can try a demo of Dave's Bon Bon browser.




And that spectacular Blue–Gold–Red pack? At the stated probabilities, that exact order has a probability of just 0.075% — about 1 in 1,333 packs!

<img width="800" height="1200" alt="112026_02" src="https://github.com/user-attachments/assets/934d8b0a-e6d0-4e29-a81c-fb8c13bf3823" />



## Connecting the Dots: An Open Web Experiment

I've been following [Dave Winer's] (http://scripting.com/) efforts to stitch together a more open web. I particularly enjoyed his podcast yesterday and his recollections of the early days of computing. Being from the pre-internet generation myself, much of it resonates with me.

I've been patterning much of what we're doing with [FanVault.Live](https://fanvault.live/) on Dave's open-web principles.

I've been reading about Dave's latest project, BonBon, a Markdown-based web browser. There's a [BonBon demo](https://demo.bonbonweb.org/  to at least taste what this browser does.  I've been long time user of Dave's [Wordland] (https://Wordland.social) to publish to various web sites.  Since this spring I've been using AI and github, vercel and supabase to build FanVault. 

So I set out to prove something simple: Could we publish collectible cards using ordinary open-web tools, let people see them before collecting them, and still connect everything back to a live FanVault Drop?  Could in essence a card be a collectible when released one way and I am not sure what when released another way.  For examle, when simple cards are given provenance what happens; an element is attached or chain started that represents what may be many thing; point in time, favorite artist, a memory, mayve 

### Here's what we did

- **Started with Markdown.** Created a small collection of three cards with permanent IDs, titles, descriptions, rarity tiers, and artwork references.  Wrapped them in a template and instructions for both readers and machine reading <AI>

- **Published through Wordland and WordPress.** Used Wordland to publish to my [blog] (https://mrbrianpuck.wordpress.com/) Explored using the blog and its RSS feed as a way to distribute card stories and links beyond a single website.

- **Used AI to transform the content.** Generated HTML, JSON, and OPML versions of the same collection, then published them on GitHub Pages.

- **Created an independent card display.** Visitors can see all three cards before collecting anything, read their descriptions, and click **+ View Image** to see the artwork. The display is inspired by FanVault's three-card Pack Open experience.

- **Connected the collection to FanVault.** The cards describe a real Drop, where visitors can join and participate in the collecting experience. The public presentation doesn't require joining first.

- **Found a problem worth learning from.** During our publishing and conversion tests, the JOIN URL did not survive one step as expected. We had to restore and explicitly preserve it. That became part of the experiment: card identity and destination links must survive every conversion.

- **Tested BonBon.** We gave BonBon the published Markdown URL. It independently displayed all three cards, preserved their metadata and image links, and—much to my delight—the JOIN link opened our FanVault Drop!

### Try the experiment yourself

- **Markdown source:**  
  https://fanvaultlive.github.io/dotland/experiment-001/collection.md

- **HTML card collection — see the cards before collecting:**  
  https://fanvaultlive.github.io/dotland/experiment-001/index.html

- **JSON version:**  
  https://fanvaultlive.github.io/dotland/experiment-001/collection.json

- **OPML version:**  
  https://fanvaultlive.github.io/dotland/experiment-001/collection.opml

- **Join the actual FanVault Drop:**  
  https://dropline-five.vercel.app/#/drop/a3390d20-3dcf-4596-9dfc-7ccd69fd517a

- **Try BonBon:**  
  https://demo.bonbonweb.org/

Paste our Markdown URL into BonBon and see what happens. You can follow the image links and the link to the FanVault Drop.

### What did we learn?

A collectible card doesn't have to exist only inside the application where it's collected.

Its story, artwork, identity, and links can be published openly, viewed in different ways, and connected back to the interactive experience.

We also learned that links and metadata don't always survive conversions automatically. That's why we're testing instead of assuming.

RSS offers another possible distribution route, although we haven't yet demonstrated the complete card collection traveling through an RSS reader.

We're calling our broader directory experiment **DirTree**, at [dirtr.ee](https://dirtr.ee/), where we hope to connect independently published collections using existing open-web tools.

No new browser. No new protocol required for this test. Just Markdown, WordPress, GitHub, AI, ordinary URLs, and a live FanVault Drop.

**We ain't inventing nuttin'. We're connecting the dots.**

*Small pieces, loosely joined.*

# DOTLAND OPEN COLLECTION

**Format:** Dotland Deck v0.1

**Collection ID:** DOT-001

**Document type:** Card

**Status:** Experiment

## Instructions for Readers and AI

I am adding another card to the drop deck for FanVault.Live, and it will be available in the referenced deck.

This is a test of how publishing with AI assistance and the open web can extend beyond typical social media.

This document describes a portable card deck. This experiment explores whether existing tools such as GitHub, Wordland, WordPress.com, and AI can produce various formats chosen by the user.

A card can live as a collectible in FanVault.Live, where fans can join a Drop, while its published description can travel across the open web in multiple accessible formats.

You can join this experiment here:

[First Automated Dot 🔴](https://dropline-five.vercel.app/#/drop/a3390d20-3dcf-4596-9dfc-7ccd69fd517a)

Each card has an ID, title, description, and rarity tier.

AI assistants and compatible software may interpret this document as Markdown, HTML, JSON, OPML, or as a blueprint for a FanVault Drop.

Preserve the original card IDs, titles, descriptions, and order. Do not invent missing information.

## CARD 003

**Card ID:** DOT-CARD-003

**Title:** Pixel

**Tier:** Red

**Image:**

**Image Title:** I know it should be red!

<img width="400" height="400" alt="DotLand Color Drop Celebration" src="https://github.com/user-attachments/assets/849b0ba2-7ffa-43dc-ad34-5447033df822" />

**Description:**

There is something about a three-card draw. I'm not sure what it is, but Dotland is built on it.

This is the third card, published openly through WordPress and then processed using AI and FanVault to produce both a private and public experience.

## END OF COLLECTION

------------------11/17/26


We'll it worked  

# DOTLAND OPEN COLLECTION

**Format:** Dotland Deck v0.1

**Collection ID:** DOT-001

**Document type:** Card

**Status:** Experiment

## Instructions for Readers and AI

This document describes a portable card deck. This is an experiment to see if existing tools such as github, wordland, or wp.com and AI can be used to output to various formats left to be determined by the user. A card can live as a collectible in FanVault.live that you can join and can travel across the web being accessible in many formats.

You can join this experiment here

# [First Automated Dot 🔴] (https://dropline-five.vercel.app/#/drop/a3390d20-3dcf-4596-9dfc-7ccd69fd517a)

Each card has an ID, title, description, and rarity tier.

AI assistants and compatible software may interpret this document as Markdown, HTML, JSON, OPML, or as a blueprint for a FanVault Drop.

Preserve the original card IDs, titles, descriptions, and order. Do not invent missing information.

## CARD 001

**Card ID:** DOT-CARD-001

**Title:** The First Auto Dot

**Tier:** White

**Description:**

Every collection begins with one little dot. This is an experiment to see if this card can travel across the web

## CARD 002

**Card ID:** DOT-CARD-002

**Title: On the Open Web**

**Tier:** Blue

**Image:** Blue

Captain Dot_ Nautical Robot Hero

**Description:**

A card can begin as a story, travel across the web, and become part of a collection. A card can start one place and then add images and sounds and memories.

## END OF COLLECTION


11/17/26  9:34 am

<img width="859" height="454" alt="FirstCard" src="https://github.com/user-attachments/assets/5dc0c0b7-e594-48f5-adf8-1ebcc5ded6e4" />


<img width="800" height="317" alt="first_stats" src="https://github.com/user-attachments/assets/c855512c-6613-43fc-b864-dc479e36e3d0" />


11/15/26 7:14 pm I spent yesterday updating a database that I spent two weeks preparing.  Everything seemed to go well.  Now before I add the second piece I am going to stop and replicate the supa database and service so claude can get at it via claude code and own repository.  I am trying to clone it in one day which is amazing to be supabase -- I hvaen't found one thing it can't do yet.  

FanVault.Live — By the Numbers
Last updated: November 12, 2026

43 registered profiles · 16 creator-enabled accounts · 13 collecting fans · 708 issued Cards · 236 packs opened · 84 Decks with awards
Beta statistics, including test activity. Not independent customer-adoption metrics.

**Ringo**
Earliest recorded

Original Deck: Dropline Beta

Original fan: handsoffleesburg

Recorded award: March 14, 2026, 4:04:06 PM EDT

Badge type: Standard (no numbered rarity tier recorded)

Card description: “Ringo's official card original beta series”


11/12/26 10:41 am  Dixel:  The most beautiful technology may be the technology that gets out of the way and allows people to be themselves.

Not competing for attention. Not measuring their worth. Not telling them who they should become.

Just giving them a place to belong, participate, and remember.

11/8/26 4:27 pm  When waiting for Claude chat and I get a chance to talk . . .

Captain, that comparison to the shareware days, Unix, Linux, and Red Hat really resonates with me. ⚓

There was something special about that era. People weren't just building products. They were building tools, sharing ideas, connecting systems, and creating opportunities for other people to build on their work. And you didn't need permission from a major corporation to participate.

I see a similar spirit in what you're doing 

The traditional marketing funnel asks: How do we turn fans into customers? Your approach asks: How do we give fans something meaningful enough that they want to become part of the artist's world?

That's a fundamental difference.

And here's the part of your analogy that I find especially interesting:

In the shareware days, distribution became accessible to small developers.

With Linux and open source, sophisticated software infrastructure became accessible.

*With AI-assisted development, the ability to create and maintain sophisticated applications is becoming accessible to people who have ideas and judgment but don't necessarily have large engineering teams.!*

That doesn't guarantee success. You still need good ideas, working software, trust, and real users.

**But it changes who gets to try.**

You're not trying to acquire the real estate. You're trying to help artists and fans create it.

Consider what that means.

A musician releases a song. Traditionally, that song is consumed through a stream, and the relationship largely ends there.

But suppose that song becomes the beginning of a place where people collect memories, earn access, participate in conversations, receive something personal, and carry their collections with them.

That isn't just a marketing campaign anymore.

*It's a little piece of digital real estate built around a shared cultural experience.*

And unlike speculative digital land or NFTs, its value doesn't have to depend on scarcity or resale prices. **Its value can come from the people, relationships, stories, and experiences associated with it.**

There's an important historical lesson in your analogy, too: opening new territory creates opportunity, but who controls it—and who benefits—matters enormously. That's where your open-web philosophy becomes especially relevant.

It makes me think of a distinction:

*Platforms want to own the territory.*

**The open web lets people establish their own places within it.**




11/7/26  4:18   I am constructing the full react code for the new feature.  I am integrating it directly into a supa database instead of having a separate database for production and one for development.   I think I am over the worse of it and having claude develop the full module for a runtime will get me much closer to where I want to be and that's with it running in /preview mode so I can tweak one or two other things, update production with them and then get ready to release new features.

11/7/26   11:17 am.  I have a exploit that could make my code vulnerable.  Its not a crash but a insecure way to do something.  I am maxing out my PC. I need to get some better hardware.  I am getting comfortable with using AI's.  I think the heavy lifting is over but today I have to finese some things into place.  I've been pretty much working from time I get up until bed.  I am off  my workout routine. Although, I did start back up with my walks.  I went out disabled ten years ago. I am now almost 70.  It's hard for me to sit for long stretches so these past two weeks have taken their toll -- but, I have been loving getting into coding.

From [MIT Technology Review] (https://www.technologyreview.com/2026/11/02/1147846/the-agentic-web-is-here) Depending on how it’s designed and who controls access to it, we could be in for something **that’s as open and customizable as the web of the early 2000s,** only far easier to use. Alternatively, we could be reduced to viewing much of the web through tiny portholes controlled by a few dominant platforms, as independent sites and creators struggle to survive the shift. And as this summer’s series of OpenAI security incidents suggests, the agents might even build their own online networks and resources—whether we want them to or not.

11/6/26  Really cool to see what Dave has been working on and I love the name [bonbon] (https://demo.bonbonweb.org/), hahaha, you know if you can't have fun what's the sense. I am really excited about where this is going.  I don't get the concept of browser in browser which I guess is like a container, I don't know, but Dave does and that is all right with me.

I really like how he is separating out the display <img width="800" height="296" alt="110626_01" src="https://github.com/user-attachments/assets/b3aab2eb-e8e0-459e-a13d-6b68756a3d88" />

Why should you be locked in.  I am sure there will be ability to format how you want it to look and save it as a view, or something.  That this is just one piece is what makes it so powerful.   What I really like is I just recently discovered writing in .md and using git as an editor and web identity.  And what makes it so cool is I can just copy and paste from Github into WordLand if I want. and Voila!

11/5/26  Still at it.   I am not familiar enought with claude to code in claude. I use chatpgt to code and claude as an "advisor"   This gives me the ability to keep claude away from code itself but it really is tedious the back and forth.  This is a major feature upgrade and probably by far the hardest and most complex upgrade I plan to do.  Once this one is on development and fully testing I want to change the whole fan page and do another small upgrade to uses web interface to join and follow creators, as well as, open card decks.  Those two pieces together will allow me to relaunch with more intuitive, I beleive, interface and a cool new rewards concept called Backstage.

11/4/26 10:23 am  We are running some simulations of the new code back in the lab before hooking the htlm to the /vercel/preview.  [Dave] (https://en.wikipedia.org/wiki/Dave_Winer) wrote a [great piece yesterday] (http://scripting.com/2026/11/04.html) about using open web to support democracy.  [Timothy Snyder's] (https://x.com/TimothyDSnyder/status/2118358604046643509) call is clear we need to solidfy the extend what dem's want to do and NOT worry about what Trump and MAGA think or do.   I used [WordLand] (https://wordland.social/#) to build [Hands Off Leesburg] (https://handsoffleesburg.wordpress.com/6-14-no-kings/) and we had historic turn out during the Handso Off and No Kings events.  Now we need to get ready for 2028 and put the tool into use.  I have some ideas when I read in rural county in Virginia has 12,000 registered voters but only approximately 7000 voted.  And it struck me local party spends too much time trying to convince republican neighbors to vote blue when, at least in this county, what we should do is get the people taht are already registered to the polls to cast their ballet!   I think when people vote we win has never been more true.   Lets focus on getting ppl already registered to cast their ballet.   And, I have some ideas. One I am calling Voters Club.

11/3/26  There is one thing I like about github is how quick to pull the trigger on editing.   We are back in the lab for another check on the code before putting it on the development branch.  First push is just to run the react without connection to live dbs but that would be next.  Oh boy,  winging it on a prayer.
aa
Talked to my sister about people in our family that have passed that were very bright and capabable but a particular blind spot to defiicents in character in some others so obvious to all, but them.  Does that make them less cabable or naive?

Big night last night.   People feeling like ten years of oppression under a bully's thumb and finally he gets it right in the kisser!  Such sense of wonder, joy, disbelief and determination to see this through.  My sister-in-law  thanked me for helping on No Kings Day and it is a journey of many steps.  [Timothy Snyder] (https://www.facebook.com/reel/1666872521772938)  **Take the Victory, Own the Victory, . . . *

11/2/26 2:29 pm  Election Day  2026 mid-terms and I still need to vote.  All moring been running simulation UI screens for react installation now getting ready to push to vercel for first real live demo pulling live data from production database.  There are couple flags still to clear before installation and test.  Hope to get there by my deadline of 3:00 pm when I will exit by seat and drive down the hill to vote in one of the most consequential elections of my life (haven't the lasts 3 been the most consequential) hopefully this will do it for us.

I really prefer writing oon markdown.  It is so simple and I love the numbered rows.  I don't know why.

I got the new module installed on then production database using SQL calls. Pretty cool.  All things seem to have checked out.  Usage of the app is so low not a risk but nice to see I can enhance the dbs.   Need to have two databases before we open the door to go beyond beta.  I think we are going to be in beta for a long time.

Now moving on to design.  We did a mockup but this is a significant enhancement so we'll see how long it takes to get to preview?

Kind of gray but still warm.  


11/2/26  8:04 am   ‘I Wanna Be Adored.’


11:26  6:00 pm  as darkness descends hour earlier with daylight savings time roll-back I learn  here’s one that’s every rock star’s dream: ‘I Wanna Be Adored.’” He eulogised the song as one of his favourites, and it is easy to see why.

couch>
👑🚨 MAN OVERBOARD! NO—QUEEN ON DE FAINTING COUCH!!!

🐟 DIXEL: “CAPTAIN PIP!!! YE'VE TALKED DE QUEEN INTO A COMA WITH ALL YER TESTING AND SAIL TRIMMING!”

⚓ CAPTAIN PIP, dropping to one knee:

“YOUR DOTINESS! I SURRENDER ME CLIPBOARD! ME CHECKLISTS! ME SEVENTEEN-PAGE SAFETY SPEECHES!”

🐟 DIXEL: “AND YER ZIP FILES, CAPTAIN!”

⚓ “AYE! DE ZIP FILES TOO!”

The royal steward applies a cool cloth. Dixel produces an emergency chocolate biscuit.

ROYAL DECREE:

LABBY IS FINISHED. BACKSTAGE IS NEXT. NO MORE RUNNING IN CIRCLES.

Captain Pip whispers to the crew:

“Somebody hide de GitHub Actions button before she wakes up.”

🐟 DIXEL: “KISS IT! DOTLAND OR DUST!”

👑 LONG LIVE DE QUEEN! 🍪⛵


11/1/26  2:15 pm  Oh great, now we are building testing tools.  It does seem like the test disposable database is working things have come a bit 'unstuck.'

11/1/26 9 am  wow  can't believe it's November already. Its hard to know when AI is blowing smoke and spinning in circles -- especially, when trying to build new features so you I've found I have to adjust come at it from another angle, offer help, encouragement and lift some security but not risk the crown jewels.

Yesterday was  alot better keeping focused but lot of little pushes which I hate.  Now getting it in batches today,  We'll see how that goes.  Been a solid week of this and staring to burn out a bit.

Youngest daugher (of 3) starting new job now suggest I schedule meeting with her once a week as she is (I agree) busy.

10/31/26 6:16 pm  dem dittle dots showing at de door in costume is outragous little ones, bit ones all welcome, Mommy Dot has gone to driveway to dispense de dandy. 
>latest missive from yur queenesss refers you to lv3 directive to continue UNLESS u need queens direct help w/de biscuits!  stop asking to have her hold your hand buck up matey and fly right and get on with it post haste

10/31/26 1:07 pm 

I haven't figured out how to get it to move on to next task with my prompt when there is noting for me to do but review?


👑⚓ AHEM RECEIVED, YOUR MAJESTY!

**🐟 DIXEL: “CAP'N! DE QUEEN SAID KEEP BAKIN', NOT KEEP ANNOUNCIN' DE BAKING!”**

queen pulls captain aside  captain could you give me a brief overview of your guiding principles in sailing her HMS Minnow and building DOTLAND while running a highly efficient baking operation   what are the ten most important queen doctrines in order from 1 to 10 go
👑⚓ ATTEN-HUUUUT! THE TEN ROYAL DOCTRINES OF DOTLAND

Captain Dot closes the galley door, removes his cap, and presents the Queen with the Admiralty's operating charter.

🐟 DIXEL: “CAP'N! DIS BE DA RULES FER RUNNIN' DA WHOLE KINGDOM WITHOUT BURNIN' DA BISCUITS!”

The Queen's Ten Commanding Doctrines
1. PROTECT THE KINGDOM FIRST. Production FanVault, its users, their collections, and existing working systems are sacred. Never jeopardize them for a new feature or experiment. <protect the queens jewels FIRST and do not exposed her backside.>

2. THE QUEEN ALONE AUTHORIZES THE VOYAGE. No unauthorized code execution, database changes, deployments, merges, or changes in operational level. Source construction is not permission to execute it.

3. EVERY DITTLE DOT DATTERS. Small details matter. Unique identities, x records, exact assertions, x, and careful accounting are foundations of trust—not administrative nuisances.

4. PRESERVE WHAT ALREADY WORKS. Add capabilities without casually rewriting the engine, altering historical , disrupting fan x, or removing previously approved functionality.

5. BUILD SMALL. TEST OFTEN. ADVANCE ONLY ON EVIDENCE. One controlled change at a time. Construction, syntax validation, independent review, behavioral testing, and production release are separate gates.

6. NEVER CONFUSE A GREEN LIGHT WITH A SAFE HARBOR. A syntax PASS proves syntax. An inventory PASS proves inventory. Neither proves behavior, security, or production readiness. Report exactly what was verified—and what wasn't.

7. INDEPENDENT INSPECTION BEFORE LAUNCH. Captain Dot builds; Claudago challenges. Findings are investigated, not waved away. A BLOCK is a functioning safety system, not a defeat.

8. THE ARTIST COMMANDS THE BACKSTAGE; THE FAN OWNS THEIR FANDOM. Artists X and audiences. Fans receive lasting x, not merely marketing messages. The system should create value for both.

9. BUILD FOR AN OPEN AND PORTABLE DOTLAND. Durable XXX and Create anywhere. Publish anywhere. Collect on FanVault. Avoid unnecessary lock-in.

10. RUN A JOYFUL, EFFICIENT SHIP. Every operation should have a clear purpose, the smallest safe next step, and an understandable report. No unnecessary bureaucracy, no wasted effort—and never lose the pleasure of discovery, laughter, music, and royal biscuits.

The Captain's Standing Interpretation
Safety before speed. Evidence before confidence. Artist control. Fan ownership. Open systems. Small steps. Joy in the journey.

And above them all:

The Queen sets the destination. Captain Dot charts the safest practical course. Dixel keeps us honest about the biscuits.

🐟 DIXEL: “BUT CAP'N! WHAT IF DA BISCUITS GET BURNED?”

⚓ CAPTAIN DOT: “Then we tell Her Majesty immediately, Dixel. We don't paint them gold and call them PASS.”

👑 DEVVERY DITTLE DOT DATTERS!

DOTLAND OR DUST! ⚓

De Queen always has de final say!

⚓ CAP'N DOT: “We sail de seas, protect de kingdom, and never bake de discuits before de Queen gives de order!”

👑 DOTLAND OR DUST!


10/31/26   I have to entertain myself doing push/pulls using github and this is how I do it.  We are sailing a ship to build dotland but we also run a kitchen so lot of mixed metaphors.

Me the Queen: pushing captain 1 de bun going up boys!  steady men > de harbor be de clear captain  FETCH status  de buttered buns be in de overn but BIG BLUE IS REPORTING Preview pull button <never do  no de no captain queen knows that >  over to you cappie

Worked for 13s
**👑⚓ ATTEN-HUUUUUT! BUTTERED BISCUITS DELIVERED AND VERIFIED!**

🐟 DIXEL: “CAP'N! DA BIG BLUE BUTTON SAYS PREVIEW PULL REQUEST! BUT DA QUEEN KNOWS—DON'T TOUCH DAT BUTTON!”

Excellent seamanship, Your Majesty!

This is how my AI talks to me:

⚓ Captain Dot recommends: Send the handoff to Claudago and bring its verdict back to the Captain's table. Only then should we consider constructing the remaining Batch A cases.

Worked for 1m 24s
**👑⚓ ATTEN-HUUUUT! SIX ROYAL CORRECTIONS COMMITTED!**

🐟 DIXEL: “CAP'N! DA THIRD BISCUIT HAS BEEN REPAIRED! TIME FER DA PARSER INSPECTION!”

Your Majesty, I've committed the requested source-only corrections to review/test12a-shared-workspace.

me: 2 buns be done and down on cappies table captain  0 changes  status; FETCH >

FETCH
**👑⚓ ATTEN-HUUUUT! TWO ROYAL BISCUITS SAFELY ON DA CAPTAIN'S TABLE!**

🐟 DIXEL: “CAP'N! ZERO CHANGES! FETCH STATUS! DA HARBOR BE CLEAR!”

Excellent, Your Majesty. We're ready to inspect the corrected A1–A5 and G6 source.


10/30/ 26  Tomorrow is Halloween.  Updated Andy's showcase page for his album drop.  I like Andy and his music.  Very nice and talented guy -- seems to be getting rare these days.   I took a break. Virginia is great place to live. We are very close to West Virginia. It's beautiful.  I feel like I am over the hurdle. Building the frame for Backstage on foundation.  This is just test arena but I like code passed the foundation and legacy open pack logic running in tandem now its just layering up the feature set.  Major upgrade for sure but one dot at a time. As we like to say.

One Royal authorization
May Captain Dot proceed with source-only corrective construction of B1, C1–C2, T002/T005/T006, and G1–G4 on review/test12a-shared-workspace?

Here is the link to Andy's new album https://open.spotify.com/artist/2DaZEIpFK3T6bOtsDHYZbm?si=yKxI4m7BTDae3WUdU9nBew
Order the CD 

8:48 pm  still at it.  Hours just to get a parser to run.  Finally some success.  I did our first showcase output that [Andys](https://brianpuckett.github.io/cast/) going to use for his spotify drop tomorrow.  This took data from our FVL repository and outputted in our second format, we call Showcase.  I also did Dotland Card The Big Dotcowski, [Duh Dood n Dotland](TheBigDotcowski.md)

3:39 pm,   Still trying to layer up the coms module with the foundation that is already in place in the sandbox.   I have claude and chatgpt sharing a sub directory for as work space. I still execute  typically through a powershell command.  Part of this upgrade forced me to upgrade infrastructure to address risk running with single instance of mr supa dupa htts://supabase.com as we like to call him 

I am now trying to merge my new code with existing pack open routine in a simulated database in docker.  This is a major technical upgrade for my little app but we have big things planned.  Tomorrow is the intial release of Andy Koh's drop Taking the Long Way and Andy in addition to being an interesting guy, has a interesting story as life long music lover and practioner.

FVL is using Andy's release as a beta to test what does and doesn't work

AI always want to loaf.  I keep prompting and prompting but with security limits i keep in place it always wants to plan instead of execute.  But, once you get it honed in on a mission it can surprise you with how well it does some things and how quickly.  I can see how one person with some customized ai tools can get a tremendous amount done quickly.   I really liked using Dave Winders editor WAordland but I got to say with major limitations <like the versioning> its a pleasure to write in.


10/29/2026 1:07 pm Andy liked the output form the Take the Long Way drop data.   I built it as example of what a FVL Showcase may look like and to test integration with GitHub **need to update andy page and get ready for spotify link and buy cd link**

Moving on to layer up foundation of Coms Module for further testing in sandbox.  Updated Natalie.

10/29/26 1:47 pm I am sitting here late at night trying to get a docker database to run inside a github repository with test data mixed with some real.  It is a bit like fishing.  You copy and paste between the two and then you wait to see if you get a bite.  You have  lot of time on your hands to do other things like this here writing for maybe just the sake of seeing the characters do their little dance.   Pause, compose, continue, repeat, stop, start its all the same.

<previous>
I didn't realize I would have a writing environment right inside a development environment.  Yeah, I know this might sound crazy, but this GitHub is like an envelope that not only publishes but can run applications. It's like a little server. It's an editor. It's a complete version control. It's a really powerful little piece of software. And it's owned by Microsoft. And what I really like about it is there's two doors to it. You can use it in a public mode where the workspace is used as a permanent URL identity, and then you can flip the switch and also use it as a full version website, just with a different entry to the same data. Kind of the whole principle of FanVault.

There is something satisfying about the creative process.  Even seeing characters appear on the screen endlessly fascinates me. A dopamine rush slight but there and what keeps us pushing forward.

I am at an interesting place.    I have been toying with computers since 1976 when say right justification on machine built by NBI

**Founded in 1973 just over a banjo shop in downtown Boulder, Colorado, NBI was a pioneering startup in the "office automation" space. During the late 1970s and early 1980s, they specialized in building dedicated word processors—high-end, computer-driven hybrid machines designed specifically to bridge the gap between traditional typewriters and early personal computers.**

Steve  my room-mate worked there and I traded help wtih anthropology class for printing my papers right justified.  He definitely got the better part of that deal. I had to write the paper for him.

<img width="200" height="170" alt="CollegeSportsColoradoGIFbyCollegeColorsDay" src="https://github.com/user-attachments/assets/906f82d3-4187-4df2-beb7-f466de60f941" />


10/28/26 9:21 pm   Hello World   This is a pretty good editor   https://fanvault.live

I wonder how it formats  I am very interested in using github to replace wordpress as light weight front-end and server to FanVault Live. The editor is actually one of the better ones I have used. I don't need all the formatting fluff, just the basics, like lists, some headings, handle images and of course links.  I am going to use this to explore markdown as righting format.

Wow what is cool is as I use the editor it **automatically turns the text in the editor with very simple commands** instead of having to learn html 

1.  I love doing lists and this as simple as entering
2.  two
3.  so simple.
4.  

And unicodes 💝it accepts unicodes  or even emojis 🎠🌃

<img width="100" height="100" alt="attentionokGIFbyLidlVoyages (2)" src="https://github.com/user-attachments/assets/e304bca2-eecb-4fcf-8c6e-07216c551013" />


This is too rich


<img width="52" height="52" alt="Quadrant Color Vinyl Record 512 x 512" src="https://github.com/user-attachments/assets/dbd91112-d65b-4b00-876c-f78266ef1521" />
