### Archive
# Features
**The feature list for versions prior to 1.0.0 can be found in the [archive page](https://github.com/ParticleCore/Iridium/wiki/Features-archive)**

---


**General**  
>
>[Dark theme](#darkTheme)  
>[Quick controls](#quickControls)  

**Player**  
>
>[Play videos automatically](#autoPlayVideo)  
>[Force max thumbnail resolution](#maxResThumbnail)  
>[Allow HFR (60fps)](#hfrOn)  

**Download**  
>
>Coming soon    

**Channels**  
>
>Coming soon 

**Blacklist**  
>
>Coming soon   

**Settings**  
>
>[Sync settings](#syncSettings)  
>[Show settings button in YouTube](#iridiumLogo)  
  
  
---
### <a name="darkTheme"/>Dark theme
###### added in 1.0.0  

Forces the dark theme state to either enabled or disabled.  
Changes are propagated live throughout any opened YouTube pages.  

---
### <a name="quickControls"/>Quick controls
###### added in 1.2.0  

Displays a set of quick controls below the video player to quickly toggle the respective option.  
At the moment only [Play videos automatically](#autoPlayVideo) is available in the quick controls  
The video page must refresh for the change to take effect if this setting was modified while a video page was already loaded.  

---
### <a name="autoPlayVideo"/>Play videos automatically
###### added in 1.0.0

Allows the automatic video playback in the video and channel page to be enabled or disabled.  
This setting is not related with YouTube's _Auto Play Next Video_ feature.  

---
### <a name="maxResThumbnail"/>Force max thumbnail resolution
###### added in 1.0.0

The max thumbnail resolution will be displayed when the [Play videos automatically](#autoPlayVideo) is turned off.  
Some videos might not have a max thumbnail resolution available, in which case the default thumbnail will be used.  

---
### <a name="hfrOn"/>Allow HFR (60fps)  
###### added in 1.1.0

Controls whether or not videos with HFR (High Frame Rate - 30+fps) streams should be available in the player quality selection list.  
The video must restart for the change to take effect if this setting was modified while a video was already loaded.  

---
### <a name="syncSettings"/>Sync settings  
###### added in 1.2.3

Allows the extension to save its settings either locally ( only the current browser has these settings ) or synced ( extension settings will be shared across Firefox browsers where the user is signed in and has "Sync addons" enabled in its Firefox account preferences ).  

---
### <a name="iridiumLogo"/>Show settings button in YouTube   
###### added in 1.2.3

Places a button on the top right corner of the YouTube web pages that opens the extension settings for users with minimalist browser setups that might not show the toolbar or users that don't want another button on their toolbar.  

---

# Features Archive
**General**
> **General**  
>
>[Default YouTube logo page](#default_logo_page)  
>[Default channel tab](#default_channel_tab)  
>
> **Layout**  
>
>[Make user images squared](#square_avatars)  
>[Improve the YouTube logo](#improved_logo)  
>
> **Thumbnails**  
>
>[Play videos by hovering the thumbnails](#thumbnail_preview)  
>[Shift key toggles audio on video thumbnail playback](#thumbnail_preview_mute)  
>[Enable player pop-up](#popup_player)  
>
> **Blacklist**  
>
>[Enable blacklist](#enable_blacklist)  

**Video**
> **General**  
>
>[Display uploaded videos number](#channel_video_count)  
>[Display how long the video was uploaded](#channel_video_time)  
>[Enable quick controls](#player_quick_controls)  
>[Comment section](#comments_visibility)  
>
> **Playlist**  
>
>[Enable reverse playlist control](#playlist_reverse_control)  
>
> **Player**  
>
>[Default video quality](#player_quality)  
>[Play videos automatically](#player_auto_play)  
>[Allow annotations on videos](#player_annotations)  
>[Allow subtitles on videos](#player_subtitles)  
>[Allow loudness normalization](#player_loudness)  
>[Allow ads on videos](#player_ads)  
>[Allow ads only on videos of subscribed channels](#subscribed_channel_player_ads)  
>[Allow HFR (60fps) streams](#player_hfr)  
>[Memorize player size](#player_memorize_size)  
>[Memorize player volume](#player_memorize_volume)  
>[Force high quality player thumbnail](#player_max_res_thumbnail)  
>[Player shortcuts always active](#shortcuts_always_active)  
>[Change volume using the mouse wheel](#player_volume_wheel)  
>[Video stays always visible while scrolling](#player_always_visible)  
>[Hide end screen cards on mouse hover](#player_hide_end_screen)
>
> **Channel**  
>
>[Play channel trailers automatically](#channel_trailer_auto_play)  

**Settings**
>
> **Settings**  
>
>[Use dark theme](#iridium_dark_mode)  
>
> **Language**  
>
>[Use modified locale](#iridium_custom_language)   
  
  
---
### <a name="default_logo_page"/>Default YouTube logo page

Defines which page to go to when clicking on the YouTube logo located on the top left corner.  

---
### <a name="default_channel_tab"/>Default channel tab

Defines which channel tab to load when clicking on a channel link or user link.  

---
### <a name="square_avatars"/>Make user images squared

Removes the circle style forced around the user and channel images which hides the corner of the images.  

---

### <a name="improved_logo"/>Improve the YouTube logo  

This is a simple tweak to the bright red YouTube logo. When enabled it will switch the YouTube logo on the top left corner to neutral color; white when using the dark theme and dark grey when using the clear theme.  

---
### <a name="thumbnail_preview"/>Play videos by hovering the thumbnails

Enables full video playback while the mouse is over the thumbnail of a specific video.  

---
### <a name="thumbnail_preview_mute"/>Shift key toggles audio on video thumbnail playback

Allows audio control using the Shift key while playing videos by hovering the thumbnails. Pressing the Shift key will toggle the audio of the video. The audio always defaults to mute when a video thumbnail playback begins.
The default volume for the video thumbnail playback is set to 50%.  

---
### <a name="popup_player"/>Enable player pop-up

When enabled a button will be displayed over video thumbnails allowing videos to be played in a pop-up window.  
When launched from a playing video it will resume from where it was playing as well as when closing the same pop-up window.  
[NOT IMPLEMENTED YET] The pop-up window can be resized and it will memorize the new size, with the minimum and default value being 533px in width.

---
### <a name="enable_blacklist"/>Enable blacklist

Blocks all videos from a channel on main pages, with the exception of Subscriptions and Channel pages. When enabled a cross button will become available on the video thumbnails, pressing it will automatically add the channel of that video to the blacklist and remove any videos belonging to that channel.  
It is possible to remove channels individually via the "Edit" button located below the setting.  

---
### <a name="channel_video_count"/>Display uploaded videos number

Displays the total number of uploaded videos in front of the video author name. This also links directly to the list of videos of that channel.  

---
### <a name="channel_video_time"/>Display how long the video was uploaded

Displays in front of the published date how long ago the video has been uploaded. 

---
### <a name="player_quick_controls"/>Enable quick controls

Displays a section located above the video description containing the following quick controls:

 - Autoplay: Allows quick control to the autoplay feature.
 - Thumbnails: Displays a small gallery with all qualities. Some qualities might not exist, in which case a grey icon will be displayed. To close the thumbnails panel click anywhere outside the images.
 - Full browser: Expands the player to fill the browser only during video playback, exiting automatically when the video ends. To exit during playback press the "Esc" key.
 - Screen shot: Extracts an exact copy of the current frame being displayed in the video. This only works when the video is playing or paused. The higher the video quality, the bigger the resulting image. To close the screen shot panel click anywhere outside the image area. 

---
### <a name="comments_visibility"/>Comment section

Controls the comment section visibility. Available options are:
 - Show: Default YouTube behavior, comments will show when the section becomes visibile
 - Hide: Prevents the comments from loading and a button is made available to load the comments on demand
 - Remove: Completely prevents the comment section from loading with no option to load them 

---
### <a name="playlist_reverse_control"/>Enable reverse playlist control

Enables control over the order in which non-random playlists can be played, this excludes mix type playlists automatically generated by YouTube.
The setting is persistent and will remain enabled or disabled for any playlist being played until it is toggled again.

---
### <a name="player_quality"/>Default video quality

Sets which quality the video player should play. If the quality does not exist it will select the one closest to it.  

_Notice: Due to a bug in the YouTube video player that is yet to be fixed by the YouTube team, the quality option might appear empty when the selected quality does not exist, however the closest quality is being selected correctly._

---
### <a name="player_auto_play"/>Play videos automatically

Controls whether or not videos on the video page should play automatically. 

---
### <a name="player_annotations"/>Allow annotations on videos

Controls whether or not annotations can be displayed on the video. 

---
### <a name="player_subtitles"/>Allow subtitles on videos

Controls whether or not subtitles can be displayed on the video. 

---
### <a name="player_loudness"/>Allow loudness normalization

YouTube provides loudness normalization on the client side, but this does not work well most of the time resulting in plenty of videos playing too low to enjoy. With this option disabled the videos will play at the volume the video author intended to play.  

---
### <a name="player_ads"/>Allow ads on videos

Controls whether or not ads can be displayed on the video page. 

---
### <a name="subscribed_channel_player_ads"/>Allow ads only on videos of subscribed channels

Controls whether or not ads can be displayed only on videos from subscribed channels. 

_Notice: This option overrides the option [Allow ads on videos](#player_ads)_

---
### <a name="player_hfr"/>Allow HFR (60fps) streams

Controls whether or not videos can play HFR (High Frame Rate) streams when available.

_Notice: There might be cases when disabling HFR streams might not be possible due to YouTube not offering the equivalent quality streams. If such is the case the HFR streams will not be disabled for that video_


---
### <a name="player_memorize_size"/>Memorize player size

The extension will remember the last player size the user changed to and enforce that size when YouTube tries to reset it.  

---
### <a name="player_memorize_volume"/>Memorize player volume

The extension will remember the last player volume the user changed to and restore that volume when YouTube tries to reset it.  

---
### <a name="player_max_res_thumbnail"/>Force high quality player thumbnail

When autoplay is disabled the video thubmnail will be set to the highest resolution possible. If this is not available it will display a generic grey YouTube icon.  

---
### <a name="shortcuts_always_active"/>Player shortcuts always active

Allows control over the video player shortcuts from anywhere on the page which would otherwise require the player to be active or selected in order to work.

For a complete list of global and local YouTube shortcuts go to the following link: [YouTube shortcuts](https://github.com/ParticleCore/Iridium/wiki/YouTube-shortcuts)

---
### <a name="player_volume_wheel"/>Change volume using the mouse wheel

When enabled the volume of the video can be controlled using the mouse wheel while the mouse cursor is over the video player. By default the volume changes up and down by 5%.

---
### <a name="player_always_visible"/>Video stays always visible while scrolling

When enabled the player will minimize into the bottom right corner of the screen once the original position is less than half visible. The player will restore it's size and position when more the original position is more than half visible.

_Notice: For the moment the size and position of the mini player cannot be changed, but it will be possible in future versions of the extension._

---
### <a name="player_hide_end_screen"/>Hide end screen cards on mouse hover

When enabled all end screen cards will become invisible only when the mouse is over the video player, except when the mouse is directly over an end screen card, which allows only that card to become visible again.

---
### <a name="channel_trailer_auto_play"/>Play channel trailers automatically

Controls whether or not the trailer video on the channel page should play automatically. 

---  
### <a name="iridium_dark_mode"/>Use dark theme

Switches the theme of the Iridium settings page from light to dark. 

---  
### <a name="iridium_custom_language"/>Use modified locale

Allows the extension to use the language modified locally by the user instead of an automatic language. This only applies to the extension UI. 

---  

# Locale Instructions

If you are interested in contributing to the locale files follow these instructions. Failure to do so will result in rejection.

---

### Creating a new locale from scratch

 - The file name must be `messages.json` in a folder with the following format `xx_XX` where `xx_XX` is the respective locale code, for example `en_US`.  
 - The respective locale code for the language you are translating must be exactly the same as the one being used by YouTube.  
 - To find which code YouTube is using for the language file follow these steps:  
   - Open YouTube  
   - Change to the respective language if it isn't already selected
   - Open your browser console
   - Enter the following code `yt.config_.GAPI_LOCALE` or `yt.config_.PLAYER_JS_URL.match(/[a-z]{2}_[A-Z]{2}/g)[0]`
   - You should get a string with the following format `xx_XX`. For example, if you have selected the `English (US)` language then the console will show the locale code `en_US`  
 - When translating the labels avoid translating names and identifiers. For example `Iridium settings` should keep `Iridium` intact because this is the name of the extension and `HFR (60fps)` should be kept intact because this is an identifier.  
 - The `message` value inside `locale-id` must be exactly the same as the language name present in YouTube in its original form. If the language is `Russian` then the `message` value has to be `Русский`. 
 - Keep the current spacing format. The extra spaces are present to make maintenance and readability easier.  

---

### Merge request  
 - Descriptions are not required to be filled in

---

### Additional note  
 - **Do not include feature descriptions in the labels**. Each feature is already linked to a detailed explanation available in the wiki. **The labels should be as short as possible** with enough information necessary for basic understanding. If users do not find that information sufficient they can click on the wiki link and read about the feature in more detail.
  

You can find all the locales currently available here: https://github.com/ParticleCore/Iridium/tree/master/src/_locales/

I always try to credit everyone that has contributed to the locales here: https://github.com/ParticleCore/Iridium/wiki

