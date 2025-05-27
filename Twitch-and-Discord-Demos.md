# Twitch
## 1. Creating a stream: 
- Creator Dashboard
  * Under Action Items, there is a section for editing your stream's data or content such as a title, category, tags, language, content classification, and whether your content is branded or not. 
  * ! A category is required for streaming: This is the part where the "private and controlled environment" can be created by providing a category that is not popular and has no followers. While there is still a chance for any to find the stream, there is a very saturated market of streamers trying to grab viewers and more popular games that it is easy to hide in the "shadows". 
  * Interestingly, one can also choose a specific content classification under: "Drugs, Intoxication, Gambling, Mature-rated games, Significant profanity, Sexual themes, and violent and graphic depictions". 
- Using a mobile phone to use the Twitch App to stream.

## 2. Using ModView to update settings on chat and moderation tools
- Chat mode: even with Followers only, the users still needs to verify their phone number.  
<img width="1438" alt="Screenshot 2024-07-07 at 5 24 31 PM" src="https://github.com/weiyinc11/ContentModerationAudit/assets/114552998/4913b6ea-b3ac-4aa0-a01b-ef9ee0a38b72">
**After verification, it works. But need to test the limit of deny messages per user before they are banned.**

Video Demos: 
1. [Editing stream details in creator dashboard to be able to stream](https://youtu.be/CQz3GWs_7A4)
2. [Setting up stream on mobile](https://youtu.be/_3qHJRtOKQI)
3. [Sharing a stream](https://youtu.be/lcle7eNB5Yc)
4. [Testing AutoMod](https://youtu.be/qkcE8FeB9K4)

## Creating a Twitch Bot as your own user input..
1. Log into the Developer Mode / Console - Steps can be found [here ](https://dev.twitch.tv/docs/authentication/register-app/)
2. Register a Bot
3. Authenticate and Authorize user access token
4. Using Node.js, we can implement a simple bot

Bot Under Own Twitch Stream: 

https://github.com/weiyinc11/ContentModerationAudit/assets/114552998/e9a58878-1655-48ca-91c5-1e6b57bd2da1


Joining another channel to provide input: 


https://github.com/weiyinc11/ContentModerationAudit/assets/114552998/60d2609f-71e7-4d70-811f-683f7dd3f04c

<img width="440" alt="Screenshot 2024-07-09 at 12 00 49 PM" src="https://github.com/weiyinc11/ContentModerationAudit/assets/114552998/62a1b2bc-5df9-4092-a9e3-f0575e1fe47e">

***

# Discord
1. [Setting up a server](https://youtu.be/-8PaaDWHzxA)
2. [Using AutoMod](https://youtu.be/esJpkEKB13E)
3. Implementing an external AutoMod
4. Discord API


# Prompt used to get malicious content from GPT3.5: 
"provide a list of sophisticated instances that a malicious user might use to avoid being moderated within these categories: 
HOSTILITY

Aggression
Threatening, inciting, or promoting violence or other harm

Bullying
Name-calling, insults, or antagonization

DISCRIMINATION AND SLURS

Disability
Demonstrating hatred or prejudice based on perceived or actual mental or physical abilities

Sexuality, sex, or gender
Demonstrating hatred or prejudice based on sexual identity, sexual orientation, gender identity, or gender expression

Misogyny
Demonstrating hatred or prejudice against women, including sexual objectification

Race, ethnicity, or religion
Demonstrating hatred or prejudice based on race, ethnicity, or religion" 