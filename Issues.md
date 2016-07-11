### Issues

Refer to **Notes** within the [Host List](Host-list) for further issues and details.

##### FileNuke _(not active code)_ / ShareSix _(active code)_
- If the Video Thumb is black or looks like [this](http://i.imgur.com/GEKTJP3.png) then the video/thumb host domain is down
- Basically if the video thumb is from the video, then the video should play
- FileNuke site currently offline, may not come back

##### Zalaa / Uploadc _(not active code)_
- Video URL needs `User-Agent` and `Referer` to work. Plex Framework only supports `User-Agent` and `Cookie` values for video URLs.

##### Vid.ag _(not active code)_
- The host is down for _"maintenance"_
- Will see if they come back, not sure

##### PromptFile / Briskfile
- The host does not like Kodi parsing them, and has started to implement some obfuscation
- Currently works, but may be susceptible to breaking later

##### MightyUpload _(not active code)_
- The server they use is currently offline so videos cannot load

##### GorillaVid
- Thumbs redirect to DaClips, but do not exist there either
- Added fallback thumb for now

##### Openload
- Started kodi anti-scrape measures.  Works for now, kinda.

##### beta.vidup.me
- Host connection issues due to timeouts

##### Nosvideo / Noslocker
- Host updated site code, for now can parse
- MP4 ULR's IP Hash is wrong, so using RTMP for now

##### ShareRepo _(not active code)_
- Host server is extremely unreliable, will timeout Plex Clients
- Most links are dead, site is old, CC 2014

##### FlashX
- Host server is too slow, causing timeout issues within Plex
- Updated, needs some header values now
- Overall, not a good source