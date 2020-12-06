### DEVLOG 13: Final Project Post-Mortem

For our final project, Kerby, Hongke, Wuji, and I worked on a Hollow Knight clone. Initially, we wanted to make it a Hollow Knight/Celeste hybrid since we couldn't settle on one or the other, but at the end, we only borrowed the art style from the latter game. We didn't clone a level in particular from Hollow Knight, but we tried to have a level that showcases all the abilities we had (dash, double jump, dark dash and wall jump). We also cloned the final boss fight from Hollow Knight, Radiance.

My part in the project was making most of the sprites, most of which are [here](https://github.com/kerbynyu/TheLastCelesteKnight-/tree/hatim/Assets/Sprites). They include sprites for [the knight](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/player/hollowMadelineRun.png), the enemies ([gruzzer](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/gruzzer/flying.png), [husk](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/husk/idle.png), [tiktik](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/tiktik/walk.png), and [Radiance](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/radiance/fly.png)), some effects like the [wings](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/effects/wings.png), breakable objects like the [statues](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/objects/statue7.png), a [tileset](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/tileset.png), and some [platforms](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sprites/platforms.png). In addition, I was in charge of the music (the [boss fight music](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/radiance.mp3) and the [end screen](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/hollowMusic.mp3)) and some of the sound effects (the [jump](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/jump.mp3) and the [footsteps](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/step.mp3) which I recorded myself, and the [slash](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/swoosh.mp3), the [cave atmosphere](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/caveSound.mp3), and the [water droplets](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Sounds/drop1.mp3) which I got and mixed from freesound.org). Finally, I also wrote code for [the sound manager in the cave](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Scripts/CaveSoundManager.cs), which plays random music phrases and water droplet sounds periodically, a [sound manager for the player movements](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Scripts/SoundManager2.cs), [some](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Scripts/dust.cs) [code](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Scripts/breakable.cs) to manage particle effects for dust and the breaking of certain objects, and [code](https://github.com/kerbynyu/TheLastCelesteKnight-/blob/hatim/Assets/Scripts/grassSway.cs) for the swaying of the grass when the player runs past it.


### DEVLOG 12: Watch: The Story of Super Mario Bros. 3. https://www.youtube.com/watch?v=MxT6IwUtLSU

The team taking inspiration from Disney World was to me the most surprising aspect, but feels obvious in retrospect. Mickey Mouse and Super Mario are two of the most recognizable characters ever, so it’s interesting to see that the world of one contributed to the massive popularity of the other and shaped its creative direction (we see the Disney parks approach in a lot of other Mario games like Galaxy, Odyssey, World, etc.). 

I don’t think I can really speak that much about the market since I’m not very well-versed in econ, but from what I gather, games are much easier and accessible to make and to play today than in the 90s, which also means that the market is saturated and it’s much less likely for a game to be successful, so I guess that the answer to the question could go either way depending on the way you’re looking at it. 

Nintendo’s marketing for Super Mario Bros. 3 reminds me of today’s viral online strategies that involve building hype using cryptic references and tweets rather than just extensive trailers that showcase the actual content (see: the Deadpool movie marketing).


### Devlog 11: How Dead Space's Scariest Scene Almost Killed the Game: https://www.youtube.com/watch?v=BQ3iqq49Ew8 - November 16th

If I had to work on a part of my game as hard as Glen’s team did on the tentacle that only lasts 4 seconds, I think I would probably just drop it and move on to something else. I do however identify with his approach to layering. If I don’t break down my work into small biteable pieces, I almost always get lost in my process and forget about the big picture/lose motivation. This doesn’t necessarily mean using organized systems like a Trello board or a planner, but it usually just involves writing a bunch of tasks on paper with check marks to fill. More often than not, I forget to actually check the boxes, but it still helps to organize my thoughts. Besides my game projects, I use checklists pretty often to organize my life, even for mundane stuff like sending an email or doing a phone call, and this helps me stop putting those things off.


### Devlog 10: Read this article on Microprose's Ill-Fated Darklands https://www.filfre.net/2019/03/darklands/ - November 9th

It seems like Darklands fell apart because of a lack of focus. The team leader failed to provide a clear direction to follow, and the amalgamation of everything the team members wanted to include ended up an incoherent buggy mess. If I were to re-design Darklands, I would probably cut out the procedurally-generated content. It seems like the magic system and the medieval/christian theme constitute a big part of what makes this game unique, but it’s hard to drive an atmosphere home when the story is so unstructured. Having a clear plot with predetermined side-quests makes it easier to actually convey what is being attempted to convey and would probably have a more lasting impact on the player.

### Devlog 09: GAME COMMUNITIES "The Gaming Library That Helped a Neglected Neighborhood Find a New Identity" - November 1st

I don’t recall having anything that looks like a gaming community back in Morocco. There were a few kids in my school that played and talked about video games, but there was very little overlap between our interests. Here, in NYU Abu Dhabi, we have a gaming Student Interest Group called Paused, of which I was president last Fall. We hosted a couple of tournaments, facilitated DnD campaigns, and played online games almost weekly in the “gaming room”, a computer lab in one of the academic buildings, from where we would almost always order KFC late at night (one of the only places open past midnight). Things are harder now since we’re not allowed in the classrooms anymore (with covid and all) so we mostly use Discord to connect with each other. While I miss the nights at the gaming room, it is nice that we play more often with alumni and people away from campus more often than before since we’re all playing remotely anyway.

I’m a bit worried about the final. Group projects make me anxious and the fact that it’s completely online with people I don’t really know makes it worse. I’m also at a pretty low point in the semester mental health and motivation-wise, so I’m worried of failing to meet the expectations of my teammates (who are all really great at their job). But I’ll try my best. 

### Devlog 08: Death Loops - October 26th

I fall pretty often into the polishing loop. I like my projects to look good, so I always spend a lot of time making nice sprites, and I end up having to do all of the coding the night before, because I can’t bring myself to visualize a game without having the actual visuals. For my first intermediate game dev project, I spent a whole weekend working on my main character's sprite. One thing that I also struggle with though is, rather than a loop, a deflation; when I submit a project, I consider it “done” in my mind, so even if I had ideas or an opportunity to develop it further in the future, I have a lot of difficulty bringing myself to start working on it again.

I tend to work on smaller projects because my attention span rarely allows me to focus on the same thing for a long period, but I would really like to learn how to work on bigger scale ones - at least, just for the sake of seeing how far I could go.

### Devlog 07: Artist Statement - October 18th

My project is a short game where you play as a spirit that must help other spirits move on to the other side. 

The first spirit is a robot janitor. He’s restless because he doesn’t know who will replace him now that he’s dead. He rests after the player gives a janitor job offer to a roomba, assuring the janitor’s legacy.

The second spirit is a priestess. Her temple was destroyed and she was murdered. She cannot move on because she doesn’t want her culture and religion to be gone with her. After the player collects pieces of her goddess’s statue and restores, she can rest.

The project was inspired from a bunch of things including Ghost Trick: Phantom Detective (for the premise; a ghost uses ghost powers to help other ghosts), Oneshot (for the look and feel of the game and gameplay mechanics), and greek mythology (for the story themes).

This project wasn’t very hard to make technically, but I struggled with making the game engaging and fun while relying mainly on text while trying not to be text-heavy. I’m not sure how much I succeeded in that. 

When I was working on the music and sound effects for this game, I was somewhat pressed on time, so I decided to make the background music using only instruments from one game’s soundfont (Secret of Mana) and the sound effects using only my voice and some objects I had on my desk (+ a lot of processing). This turned out to be a pretty fun process, and the limitation I imposed on myself kept me from the sort of analysis paralysis I usually get when I start working on a project.

### Devlog 06:Reading “10 THINGS I LEARNED IN ONE YEAR OF KEEPING A DEVLOG” + Devlog - October 11th

For my capstone project, all my classmates are working on different kind of projects, and I’m (I think) the only one working on a video game so it’s a bit hard to keep myself accountable and have clear goals every week, but having to write a devlog every week has motivated me to have some sort of work to show. The part about wanting feedback and then almost always ignoring it, is painfully relatable. This is particularly hard because very few (if any) of my friends/professors do any game dev (or music composition or comics for the matter), so it’s always very easy for me to go “oh well, they don’t really know what they’re talking about so their opinions don’t matter” whenever I receive criticism from them. 

For my midterm, I’m working on a game where you play as a spirit that helps other spirits move on to the other side. The first one is a janitor robot who is worried that no one will take over his position. He moves on after the player gives a job offer to a roomba, assuring that the spirit has a successor. The second one is a priestess who had her goddess’s temple destroyed. She moves on after the player collects pieces of and restores a statue of the goddess. I’m pretty much with the first part, so this week, I worked on making sprites for the second part; the priestess, the statue, and a tileset for the environment. I also started building the environment for the priestess and writing code for her behavior and to identify when the player has collected enough pieces to restore the statue. On another note, I noticed that even after using no filter, some of my sprites would still render with distorted colors. I fixed this by changing the rendering mode from automatic to RGB (32 bits). Next, I need to finish building the second level, find some way to transition between the two, and make and add some music and sound effects.


### Devlog 05: A visit to ID SOFTWARE 1993: https://www.youtube.com/watch?v=Q65xJfVkiaI - October 4th

Using an asset as a placeholder mid-development until you make the rest of them - aka the part with the chainsaw making gun noises - is a pretty relatable experience. A lot of times during my development though, I end up running out of time and leaving out those “placeholders” in the final experience. I wonder if the team who worked on DOOM faced similar issues and how many of the stuff that’s in the game today was only meant to be temporary. 

My ideal work environment would have a lot of natural light. It would be pet-friendly and my friends would be around so that I can always take breaks to bother them. There would be a lot of snacks and tea, and a KFC nearby. 


### Devlog 04: https://www.youtube.com/watch?v=sw0VfmXKq54 - September 27th

Not having a graphic editing tool and a graphics engine and having to write every pixel’s position probably wasn’t the most difficult part to overcome, but it still sounds like it was really bothersome. As someone who thinks a lot visually, I imagine not being able to directly edit an image and having to go pixel by pixel to limit me a lot in my creative process.

I’ve always been a mythology nerd so it’s definitely something that I would love incorporating in my games. I’m currently working on a fantasy world with its own original pantheon (a god of death, change, growth, etc) and a creation myth that involves a spider and a fly. For now, these characters have mainly lived in my comics, but I’d like to make a game that features the in the future.


### Devlog 03: https://www.youtube.com/watch?v=NwPIoVW65pE - September 20th

The problem that bothered me the most while working on my Rube Goldberg machine was the inconsistency of the physics engine; every time I started up my project and pressed the spacebar again, the resulting interactions would be slightly different, throwing me in a cycle of micro-adjustments, things working until they stop working again, more adjustments, etc. I can’t really say that I fixed this but I tried my best to minimize it by restraining movement so that there’d be as little randomness involved as possible (by adding borders for example). I really wanted to keep some of the more fun yet risky stuff though, so my system still only works like 25% of the time  (I was lucky to record a perfect iteration on my first attempt). Another potential fix could’ve been to stop all physics until the spacebar is pressed to make sure everything always starts at the same time, but I couldn’t figure out how to do that.

The physics in Human Fall Flat make the game very fun to watch. Objects stick easily together and drag around, and player characters wobble around and take no damage after falling from any height, making for a very clumsy and dream-like experience.

### Devlog 02: Building Thousands of Tiny Interactions Into "Hidden Folks" - September 13th

One constraint that I could relate to was the issue with contrast. As someone who draws a lot with black ink, I struggle often with making my images readable and allowing the viewer to distinguish all the elements without using colors, so I value clarity a lot when I see works such as Hidden Folks’ art. It’s also cool that they used this to their advantage to make some puzzles more challenging (targets hidden by bad contrast). 

Coming up with an original idea for a project and sticking to a vision is always challenging. Jongh’s approach to Hidden Folks - starting from Tegroeg’s art and collaborating with him - sounds like something that would simplify this process. I’d like to work in a similar manner in the future.

### Devlog 01: The Door Problem - September 6th

The roles that sound the most interesting to me are game designer, character artist, creative director, composer, and gameplay programmer. I like these roles because they seem to be the ones that require the most creative input and occupying them would make me feel like my decisions actually matter. Ideally though, I’d do something that involves several of these roles at once since I would probably get bored otherwise. Technical roles like QA tester, Localization, Publisher, etc don’t sound super interesting to me so I don’t have a lot to say about them. Roles like Environment Artist, Animator, and Core Engine Programmer however I particularly feel uneasy about. They’re close to my interests, but they sound like extremely tedious/repetitive jobs, so getting stuck at one of these roles in some big game company where I get little to no freedom just so I can pay the bills is something that makes me anxious about post-grad.