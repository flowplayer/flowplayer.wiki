*  make sure your server transmits the correct MIME types / content type headers for your video files. Many browsers depend on correct headers. See http://flowplayer.org/docs/setup.html#mime-types . You can check the transmitted type with the developer console of your browsers (usually F12 on Windows) by looking at the details of the request for the video file. [we should have a sceenshot here] 

*  make sure your server transmits videos with byte-range requests (accept: bytes). Using content-attachment or similar delivery will break seeking and time display. See http://flowplayer.org/docs/setup.html#server-side .

*  if you experience problems in Firefox or Chrome with MP4 videos, please note: Chrome's hardware accelerated MP4 codec can fail, depending on the graphics hardware and driver. Also Firefox < 23 on Windows and any non-Windows Firefox cannot play MP4 in html5 mode, but will fallback to Flash. Therefore, always offer a webm version of your video first in the nested source tags. See http://flowplayer.org/docs/known-issues.html

*  you should also set preload="none" in the <video> tag to save bandwidth and work around problems in playlist setups; certain browsers restrict the number of simultaneous connections to the same source domain, which can lead to problems with playlists. It is also recommended to use a splash setup. 

*  when deploying MP4 make sure it is correctly encoded (note many mobile devices do not support high encoding profiles in browsers), and that the MOOV atom is at the beginning of the video file. See http://flowplayer.org/docs/encoding.html). Also remember you cannot seek to unbufferd positions in the timeline with the Flash engine unless you have a rtmp source.
* We observed some browsers get confused by additional tracks besides video and audio tracks. Also the video track should be the first, _before_ the audio track. Internet Explorer seems also to stumble about custom atoms in MP4 videos.

*  mobile devices: remember most mobile devices cannot play videos encoded at hight bitrates, with variaable frame rate or MP4 with high/main profiles and high levels. See http://flowplayer.org/docs/encoding.html . 

* if html5 videos do not play on Windows Server 2008 or specific Windows N / KN versions, ask your users to either install the Desktop Experience Package http://technet.microsoft.com/en-us/library/cc772567.aspx  or Windows Media Player. The html5 video codecs needed for Internet Explorer and Firefox are bundled with those packages. 

* See also See http://msdn.microsoft.com/en-us/ie/ff959805.aspx



* - how do I find out about this?

* most browsers offer a development console, typically invoked with F12 on PC keyboards.