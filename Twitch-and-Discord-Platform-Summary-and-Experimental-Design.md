### [Platform Demos](https://github.com/weiyinc11/HateSpeechModerationTwitch/wiki/Twitch-and-Discord-Demos)

|                                	| Message / Content Moderation Level                                                                                                                                                                                                                                                                                                                                                                                                                                                                          	| User Moderation Level                                                                                                                            	| Platform Moderation Level                                                                                                                                                                                                                                  	|
|--------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Twitch - Definite Use of ML    	| 1. VIEWER - Chat Filters<br>2. STREAMER - AutoMod + Smart Detection                                                                                                                                                                                                                                                                                                                                                                                                                                         	| 1. STREAMER - Suspicious User Detection / Ban Evasion Detection (Under Suspicious User Controls)                                                 	| 1. According to NetzDG Transparency Report, Twitch scans for: <br>- Offensive usernames, spam / scams, offensive emotes and bots, and content within livestreams like extreme violence, porn, gore..<br>- Globally Banned keywords<br>2. Machine Detection 	|
| Twitch - No Use of ML          	| 1. VIEWER - Content Classification Label (CCLs)<br>2. VIEWER - Hide Labeled Content and Sexual Content Blur<br>3. STREAMER - Block Hyperlinks (removes all except those of streamer / mods) <br><br>4. STREAMER - Channel Rules (all users must agreed to when first join)<br>5. STREAMER - Non-moderator Chat Delay (provide mods time to review messages before appear in chat)<br>6. STREAMER - Chat Modes (Follower-only, Sub-only, Uniquechat (no repeat messages), Slow (cooldown 120sec), EmoteOnly) 	| 1. VIEWER - Block Stranger Whispers<br>2. STREAMER - Phone and Email Verification                                                                	| 1. User Reporting<br>2. Review and Enforcement (Human Review Team that support 25 languages over 24/7/365)                                                                                                                                                 	|
| Twitch - Not Sure              	| 1. STREAMER - Blocked and Permitted Terms and Phrases (Wild card)                                                                                                                                                                                                                                                                                                                                                                                                                                           	|                                                                                                                                                  	|                                                                                                                                                                                                                                                            	|
| --------- | ------------------------                                                                                                                                                                                                                                                                                                                                                                                                                	| -------------------------| ------------------------                                                                                                                                                                        	|
| Discord - Definite Use of ML   	| 1. PLATFORM - "Image hashing and Machine-learning powered technologies that help us identify known and unknown CSAM."<br>2. ADMIN - Explicit Image Filter<br>3. ADMIN - AutoMod's Spam Content Filter<br>4. ADMIN - AutoMod's detection of harmful links / malware (via Custom Keyword Rules?)                                                                                                                                                                                                              	| 1. PLATFORM - "Machine Learning models that use metadata and network patterns to identify bad actors or spaces with harmful content and activity 	|                                                                                                                                                                                                                                                            	|
| Discord - No Use of ML         	| 1. USERS - User Reports<br>2. ADMIN - Community Guidelines<br>3. ADMIN - AutoMod's Keyword Filter (Operates like Twitch) and Commonly Flagged Words filter                                                                                                                                                                                                                                                                                                                                                  	| 1. ADMIN - Verification Level for users joining the server                                                                                       	| 1. PLATFORM - "Human-led investigations based on flags from our detection tools or reports"                                                                                                                                                                	|
| Discord - Not Sure             	| 1. ADMIN - AutoMod's Spam Filter (Mention Spam)                                                                                                                                                                                                                                                                                                                                                                                                                                                             	|                                                                                                                                                  	|                                                                                                                                                                                                                                                            	|



# [Twitch Safety Structure](https://safety.twitch.tv/s/article/Safety-at-Twitch?language=en_US#4Service-LevelSafety)
> ## 1. [ AutoMod](https://help.twitch.tv/s/article/how-to-use-automod?language=en_US)
> > - "Uses machine learning and natural language processing algorithms to hold risky messages from chat" to be reviewed by a stream's human moderator team
> > - "streamers can establish their own reliable baseline for acceptable language and around-the-clock chat moderation... detects misspellings and evasive language automatically"
> - Holds messages it automatically deems inappropriate for moderators to "Allow" or "Deny" in the stream's chat
> - Provides levels of moderation strength: <br/>Level 1 (Discrimination and Smart Detection) 
> <br/> Level 2 (level 1 + sexual content and hostility) <br/> Level 3 (stronger level 2) <br/> Level 4 (level 3 + profanity)

> | Category        | Description                                                                                                                  |
> | --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
> | Discrimination  | Race, religion, gender, etc. Hate speech falls under this category.                                                          |
> | Sexual Content  | Words or phrases referring to sexual acts and/or anatomy.                                                                    |
> | Hostility       | Provocation and bullying                                                                                                     |
> | Profanity       | Expletives, curse words, and vulgarity. This filter especially helps those who wish to keep their community family-friendly. |
> | Smart Detection | Detects unwanted messages (including spam) based on mod actions taken in your channel. Currently available in English only.  |

> ## 1b.[Blocked and Permitted Terms and Phrases](https://help.twitch.tv/s/article/how-to-use-automod?language=en_US)
> - Setting private or public blocked terms / phrases : Private terms will not be visible to creator's moderators (?) 
> - Able to block "global and sub emotes" as well as wildcards to block words with a certain word structure or prefix/suffix using "*" 

> ## 2. [ Ban Evasion Detection](https://help.twitch.tv/s/article/suspicious-user-controls?language=en_US)
> > - "relies on machine learning to flag "Possible" or "Likely" channel-ban evaders who enter your chat":https://safety.twitch.tv/s/article/Using-Machine-Learning-to-Curb-Ban-Evasion?language=en_US
> - Default setting ensures that messages sent by possible ban evaders will be "automatically monitored" --> flagged for moderators and streamers to review in ModView
> - Users under Active Monitoring Status: Chats still appear in the chat but will be flagged and can be restricted via ModView
> - Restricted Status of a flagged user: no messages sent will be shown in the chat

> How to: 
> ![image](https://github.com/weiyinc11/ContentModerationAudit/assets/114552998/f661db30-3d62-46d1-90e5-a88ffa73d2dc)

> ## 3. [ Content Classification Labels (CCL) ](https://safety.twitch.tv/s/article/Viewer-Controls?language=en_US)
> - Streams labeled with the CCLs selected to filter out will not be recommended to the viewer. However, streamers that a user follows will have this function applied to their streams. 

> ## 4. [ Hide Labeled Content Toggle](https://safety.twitch.tv/s/article/Viewer-Controls?language=en_US)
> - Removes streams under categories of Drugs, Violence, Significant Profanity or Vulgarity, Mature-Rated Games for logged out users

> ## 5. [ Chat Filters and Block Whispers ](https://safety.twitch.tv/s/article/Viewer-Controls?language=en_US)
> - Person AutoMod that follows a user / viewer to any chat / channel entered 
> - Set filters for discrimination, sexually explicit language, hostility, and profanity
> - Strangers : "NOT: someone you follow, some you subscribe to, one of your mods, one of your editors, or Twitch staff" and does not allow them to initiate a whisper chat with you.

> ## 6. [ Twitch Platform-wide ML based tool](https://safety.twitch.tv/s/article/Safety-at-Twitch?language=en_US#4Service-LevelSafety)
> - "We make sure to collect training data from a broad sampling of expert labeled data (either internal.. labeled by our policy and Trust & Safety teams or by external vendors using criteria provided by our policy team)"
> - Works against bias monitoring and mitigation work for biased datasets
> - Based on "credible user reports", temporarily takes down content that is potentially harmful until human review can execute moderation actions. 

> ## 7.[Machine Detection](https://safety.twitch.tv/s/article/Safety-at-Twitch?language=en_US#4Service-LevelSafety)
> - "Scan content on the service and then flag it for review by human specialists.. Examples of this type of content are nudity, sexual content, gore, and extreme violence." 
> - This may include chat messages but also the stream content itself.

> ## Non-ML Tools for Messages in Twitch Chat: https://safety.twitch.tv/s/article/Chat-Tools?language=en_US 
> ## Phone and Email Verification: https://safety.twitch.tv/s/article/Securing-your-Chat-with-Phone-and-Email-Verification?language=en_US
<br/><br/>

# [Discord's Approach to Content Moderation](https://discord.com/safety/our-approach-to-content-moderation)
> ## 1. [AutoMod](https://discord.com/safety/auto-moderation-in-discord#:~:text=Built%2Din%20moderation%20features,will%20find%20the%20Moderation%20settings.) and [What is AutoMod Doc](https://support.discord.com/hc/en-us/articles/4421269296535-AutoMod-FAQ)
> - Keyword Filters and Commonly Flagged : allows custom words, "*" for prefix and suffixes, as well as a set of words under predefined categories: Insults and Slurs, Sexual Content, and Severe Profanity
> - Spam Filters
>   Mention Spam: When a message includes "excessive mentions for the purpose of disrupting your server and unnecessarily pinging others"
>   Spam Content: "using a model that has been trained by messages that users have reported as spam to Discord... However, this filter isn't perfect and might not catch all forms of spam, such as DM spam, copy/paste(pasta) or repeat messages"

> ## 2. Explicit Image Filter
> - Varying levels that are offered: 
>   Don't scan any media content - No moderation
>   Scan media content from users without a role - "stop new users from filling your community with unsavoury imagery"
>   Scan media content from all members - "everyone, regardless of their roles, isn't posting unsavoury things"

> ## 3. AutoMod's Detection for links to malware
> - No documentation or explanation but brief mentions in FAQ: https://support.discord.com/hc/en-us/articles/4421269296535-AutoMod-FAQ