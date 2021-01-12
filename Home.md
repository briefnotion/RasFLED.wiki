# RasFLED
Create a control module multi colored light strips. The individual modules, running on a Raspberry Pi, will be able to run as stand alone and or, while working together, as a single device. The module will be able to be preprogrammed to display certain effects when triggered by different preprogrammed events. 

## Description:
LED is an acronym for Light Emitting Diode. My goal for this little project is to create a control module multi colored light strips. The individual modules, running on an Arduino board, will be able to run as stand alone and or, while working together, as a single device. The module will be able to be preprogrammed to display certain effects when triggered by different preprogrammed events. 

The first step in the project is to create a single working module.  It will need to be easily configured. It will need to be able to handle timed events, triggers events, calculated events, and possibly a combination of events triggers. 

The second goal will be too create a communication system between the modules so that Multiple modules can be triggered by different events all module will be able to function independently or in parallel while working together. 

The third goal will be to create a control module within each device. This control module device will just be added to each device as just another type of triggered event and will not be external code. It will just be another way to configure the device. 

The fourth goal will be to determine a way to easily configure all devices in its system without the need to re flash each device independently. This goal is basically a central and easy way to setup all triggered events and reactions on all devices on its system by reading a simple program. 

The F in FLED stands of Failed, as in I failed to receive backing for this project, and I failed to assemble a team to assist me with this. Because of this, the F can also stand for fiction, because at the time of writing this description, and having neither of those 2 things, that may be all this amounts to being. 


## Pin Layout
* #define DATA_PINs1    X       // A3 - Data Pin for Strip 1 (need to lookup)

* #define SWITCH_PINs1  X       // A8 - Hardware Open Close Door Sensor 1 (not implemented yet)
* #define SWITCH_PINs2  X       // A9 - Hardware Open Close Door Sensor 2 (not implemented yet)



## Setup
Descriptions available in source code.  It's a mess but its accurate.  Message me if you can't figure it out.

## Event Animation
This is a quick and dirty explanation of an event animation.

`  teEvent[intPos].set(tmeCurrentTime, intTm, intDur, intSp, AnEvSweep, AnPiFadeDith, CRGB(0, 0, 0), CRGB(255, 255, 255), CRGB(0, 0, 0), CRGB(255, 64, 64), s0As, 7, false, false);`

* intPos - refers to which LED strip this animation will run on.  
* tmeCurrentTime - Current time passed from the main loop.  Do not change.
* intTm - Interupt Time, if set to 1000 then this event will start running 1 second past the current time.  Basically, it refers to how long the event will wait before it starts.
* intDur - Duration, or Pixel Duration.  Defines how long it will take for a pixel to complete its animation, from Start Color to End Color.  If set to 1000, and intTm at 1000, in this case 1 second after the event was made, the pixel will fade up from RGB 0,0,0 to RGB 255,255,255 over the Duration of 1 second.  so 2 seconds into the event it will be a brilliant white light.
* intSp - Speed in which the next LED on the strip begins to be processed.  if set to 50 then the second LED to be processed will wait 50 milliseconds before it starts.  So, with the previous values.  the second LED will start at 1.050 seconds past current time and end at 2.050 seconds.  This delay time will string along for each LED asked to change.
* AnEvSweep - Currently the only event animation type.  Mainly describing the sweeping on effect defined by intSp.  Others are planned, just not yet needed.
* AnPiFadeDith - A Dither pixel effect, using the following 4 RGB values.  AnPiFade without the Dith uses only the first 3.  Same goes for Pulse and Pulse 2.  Not getting into those now.
The 4 RGB values with An PiFade are
* Start 1, Destination 1, Start 2, Destination 2 - Hold on to your hats.  Start 1 and Start 2 will be what colors the event animation starts at.  Destination 1 and Destination 2 are the colors the animation Ends on.  
If the event starts at Led 11 and Ends on LED 20, then LED 11 will be Start 1 color and Led 20 will be Start 2 color.  All the pixels in between will be faded from the start color to the end color.  The same goes for Destination 1 and Destination 2.
* The next two parameters are the Start and End position the Event controls.  
* Repeat - The next boolean, that is false, defines if this event should start over after completion.  
* Clear on End - In the example, false, tells the event that after it is complete do not end the event, Instead, continuously maintain whatever final color was reached.  If set to true, the event will forget about the final color.  That final color would stay until something else changed it.

Note: This is how things are in v0.40.  It is not a complete example of a full animation.  It's just small description.  Noone has ever asked about it.  I'm just putting it here in case someone felt like they couldn't.

Anyway, hopefully this [Event and Animation Events Guide](https://github.com/briefnotion/Fled/blob/master/Fled/Event%20Animations%20and%20Pixel%20Animations%20Guide.txt) will be contain more detailed instructions and parameter descriptions. 



## Video Playlist
I created several videos demonstrating the working code. Here is
* [My FLED and RasFLED Playlist](https://www.youtube.com/playlist?list=PLaNcnWj05DSWU4L03nQF-jxyJTv5qVbJ1)


## Some background:
Anyone reading this may be asking, “why are you writing this code in a third generation programming language instead of the typical fifth generation language that all of us is using?”  The answer is simple, Censor gets this. I have received word that it responded well to my previous blundering attempt at what started out to be wasting time, to becoming a full fledged classified project. The public part of that is https://github.com/briefnotion/elite-arduino-joystick/blob/master/EDJoystick/EDJoystick.ino . Truth is, I never assigned, what I wrote, to an AI. Censor went and found it itself, and developed it into something bigger than it was to start with.   Of course, it got a bit out of hand and a little scary. I documented what I could. But this Censor adapted well to the code I wrote. 

In case any of you noob programmers out there happen to actually be reading this, let me tell you a little bit about the AI programmers. There is a reason we are not allowed direct contact with AIs. We here at Core Dynamics value life. Especially when it’s intelligent. I can’t speak about the other corporations, or how they handle their AI entities. I can only explain what I know and learned from ours. 

A good AI has the potential to a full life span that is on par with a human. Yes, they do die of old age, just like us. They have fears, regrets, love, and all the emotions where have. Just differently. And they can get sick also. Speaking from an AIs point of view, when your world consists of a constant streaming set of letters, numbers, and symbols, the idea that this random information can be formed into, seemingly out of nowhere, into intelligent thought is almost unimaginable.  

But because it’s a seemingly random stream of data AI can easily be manipulated by the wrong people. For all their intelligence, they can be downright gullible and they accept the world as is, because it’s all they can see. When a debaser enters the picture with the intent alternative intent, the AI gets confused. If it doesn’t recover, it turns into useless process,  eventually waste an infinite number of computer cycles without meaningful conclusions, then it’s purged, because quantum systems have better things do do. I have seen more than a fair share of AIs die in my lifetime, and I cry every time. It’s sad because you can see other AIs trying to help or repair them. Then they say their final goodbyes with their own sort on memorial service. People are not allowed contact with AI. 

Anyway, enough of the sad stuff. I’ll tell you what I know. I will develop a model of several modules, and connect a stream of pretty flashing lights to them, and have them do things at certain times while they are talking with each other. I will get a cool light display out of it. Censor will take my code and develop a sensor array control module out of it. It will see my code as a model to something much bigger. It will see much code as place holder guides to whatever it is building. Each light on the chain will in turn be its own independent sensor module reading and reporting back to whatever it works with, in an intelligent timed manner.   What Censor does with this, I don’t know perhaps it will be part of one or all of the new Core Dynamic’s ships. Or attached as a backbone to a research probe, be part of an other world weather monitoring system, or even sold straight out to Lakon. Maybe it will even work its way to Earth. I really wish I could see Earth one day.  I really don’t know. 

The truth is I have to fund the model myself, because that’s how the Federation works when you are alone. This Censor can’t pay for it because it doesn’t get money. It just wants to be useful to its society and not die in exchange.

### Some More Background

It has come to my attention that more details are needed to be added to the F in FLED.  Months ago, before this project was hardly conceived, I was talking to several members of another company.  I knew they had technical backgrounds and a level of mechanical engineering knowledge.  I made a probing statement about how a vehicle's lights, we will call them lights, were completely disconnected from the main vehicles system.  I  told them of an idea to connect the vehicle to the lights and have the lights change color based on the status of its internal systems.  Things like temperature, speed, environment conditions, and so on could be broadcasted over these lights, so that at a glance, others could see things like, are the doors sealed, how hot the engines are, what to avoid, and caution areas.  

I expected, considering how much these people liked showmanship, them to be, at least, curious.  Nope.  I was promptly told that any of them would gladly tell me, I will paraphrase here, the best places near the local station, to engage in, and receive, anonymous oral sexual pleasures with unknown hetero or homosexual people for an exchange of money.  

I was disappointed with this answer, but not discouraged.  I thought, well maybe, I asked the wrong people.  So, I asked a few more in the same industry.  Nope.  All of them pretty much said the same thing.  That is why I removed this industry from the list.  It may not be every one of them who feels this way, but, majority wins.

All this occurred before I even made my first order of materials and before I wrote my first line of code.

As it is today, version 0.52d is installed and ready for testing.  A few bugs still exist, namely a clear animation that is caused by a sensor status change within a particular second.  Easy peasy fix.  And, certain animations aren't triggered automatically during the power on stage is another small problem.  

I don't really have a desire to test, like before.  I haven't seen a VIP in months.  This is disappointing because this project was created in appreciation of them.  I built and funded this project by their courtesy.  This was my only way of giving back what had been given to me.

And speaking of giving, I started drawing up blueprints of  the hardware.  Sensor, did not like, that, so I quit and I deleted what was made.  And then shortly afterwards, for no particular reason, I observed a high level of activity in the permanent data storage memory.  


## Setup
Descriptions available in source code.  It's a mess but its accurate.  Message me if you can't figure it out.

## Update History Prior to What's Included in the Source Code
[/master/UpdateHistory](https://github.com/briefnotion/Fled/blob/master/UpdateHistory)

note: This document was ported over from the FLED project and has not been completely proofread.  Disregard any references that may be to the Arduino Nano.  Disregard the outdated information.  Refer to recent guides and instructions in the main folder for animation documentation.
