Welcome to the How-to-broadcast-to-Youtube-in-perfect-1080p-60fps-using-obs wiki!

### Notes
A regular match in Company of Heroes 1 Multiplayer.

Would appreciate your donations, thank you:
https://www.paypal.com/paypalme/boqsc

Steam Profile: 
https://steamcommunity.com/profiles/76561198072601792/

Graphical Settings for Recording and Streaming
https://steamcommunity.com/sharedfiles/filedetails/?id=2965120896

Graphical Settings Test Results
https://steamcommunity.com/sharedfiles/filedetails/?id=2965120958

Video Tags
#coh1 
#classicmatch 
#nocommentary 
#nocommentarygameplay
#multiplayer 
#match 

Category Tags
#ww2 #realtimestrategy #rts 
#strategy 
#gameplay 
#competitive 
#online 
#team 
#coop 
#walkthrough 
#live #livestream 

Company of Heroes is a 2006 real-time strategy video game developed by Relic Entertainment and published by THQ for Windows and OS X operating systems. It is the first installment of the Company of Heroes series.

____Recording and Gameplay____
Laptop: Y520-15IKBM (Lenovo) - Type 80YY

Laptop Specs: 
Intel Core i5-7300HQ
Nvidia GTX 1060 (Mobile Max-Q)
Samsung 860 Evo 500GB
Kingston KF3200C20S4/8G 2x8GB

Software: Open Broadcaster Software | OBS
OBS Sources: Game Capture + Application Audio Capture
OBS Plugins: win-capture-audio v2.2.3-beta
https://obsproject.com/forum/resources/win-capture-audio.1338/

OBS Notes:
Remember to use Youtube Stream Key instead of connecting to Youtube Account.
Youtube Stream Key Does not require creation of stream before starting a stream.

OBS  - Settings - Stream - Service - Youtube RTMPS:
Press button "Use Stream Key Advanced" 
Press button "Get Stream Key"

OBS  - Settings - Output"
Streaming: Video Bitrate: 51000 Kbps
(Default is 4500Kbps)

OBS  - Settings - Stream:
Warning: Never try to set "Ignore streaming service settings recommendations"
You will have a inaccessible broadcast/stream upon completion.
The limits are: 
Video Bitrate: 51000Kbps 
Audio Bitrate: 128Kbps 

To get 256Kbps audio in the broadcast you have to buy Youtube Membership.
It is still very low for an audio. Consider streaming on Twitch or other service for more quality streaming than Youtube.
https://www.4kdownload.com/nl/blog/2020/06/17/youtube-myth-debunked-320kbps-audio-streaming/

Youtube Stream Settings:
Stream Latency: Normal latecy
(It's better to set to Normal latency if you have high latency on your speed test.)

Poor STREAMING Artefacts
It is better to use 48fps if your latency is around 20ms:
OBS  - Settings - Video:
Common FPS: 48fps(No streaming artifacts unlike in 60fps)




------------------
NEW test in 1080p 60 FPS with HLS Stream Key:

Open https://studio.youtube.com/channel/UCNcZgUvVZHIoOVTL4CkuUKQ/livestreaming
Stream Key - Create new Stream Key:
Streaming protocol: HLS (Advanced)
Turn on manual settings: Yes
Resolution: 1080p (3000 Kbps - 6000 Kbps)
Turn on 60 fps option: yes

OBS - Stream:  
Service: Show All...: 
Service: Youtube - HLS
Use Stream Key

OBS - Settings - Output:  
Video Bitrate: 5000Kbps
Audio Bitrate: 160Kbps

OBS - Settings - Video:  
FPS values: 60 fps

NEW research results for 1080p streaming

Setting stream key to HSL 1440p  Improved streaming quality significantly.
OBS - Settings - Output:  
Video Bitrate: 13000Kbps 
Audio Bitrate: 160Kbps

Even if recording is at 1080p, it is better to set the streaming manual resolution to 
as high as possible according to how much kbps your internet can handle.

Latest settings:

OBS - Settings - Output:  
Video Bitrate: 30000Kbps 
Audio Bitrate: 160Kbps

https://studio.youtube.com/channel/UCNcZgUvVZHIoOVTL4CkuUKQ/livestreaming
Streaming protocol: HLS (Advanced)
Turn on manual settings: Yes
Resolution: 4k (30Mbps)


[320Kbps AUDIO TEST ON 4k HLS Youtube Stream Key]
NEW testing information: 320Kbps seems to be allowed by Youtube and streams, not sure if it gets compressed to 160kbps.
But yeah these settings these settings seem to work:

OBS - Settings - Output:  
Video Bitrate: 30000Kbps 
Audio Bitrate: 320Kbps


Overall General Sidenotes while streaming:
Always remember to launch  OBS on the same dedicated GPU on which your game is running. Do not use integrated video card unless you can run Stream/record and game on it at the same time. If you will try, to run OBS and Game on different GPUs - Source: Game Capture  will see and record only black screen.