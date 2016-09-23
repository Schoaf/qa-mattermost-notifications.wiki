# Example:
![Sample post](https://github.com/Schoaf/qa-mattermost-notifications/blob/master/docs/MattermostPlugin_post.png)

# Credits: 
This plug-in was derived from the HipChat plug-in for Q2A by jhubert (https://github.com/jhubert/qa-hipchat-notifications).

# Installation:
Just create a new folder in 'qa-plugin' where you put in all the files and folders from this repository.
Next time you start the admin console in Q2A you will have the new plug-in in 'Plugins'.

# Configuration:
## Open the configuration:
Open the plig-ins configuration menu by clicking on 'options'.
![Admin Panel Plugin](https://github.com/Schoaf/qa-mattermost-notifications/blob/master/docs/MattermostPlugin_admin1.png)

## Configuration options:
Straight forward:
![Admin Panel full configuration](https://github.com/Schoaf/qa-mattermost-notifications/blob/master/docs/MattermostPlugin_admin2.png)
* **Incomming webhook URI:** Create a new 'Incomming Webhook' in Mattermost. Once it is created you will see the webhooks URL including the token. Copy that URL here.
* **Channel to post in:** Channel ID where to post in (usually its name replacing spaces with '-'
* **Name of the bot:** This will be shown as the author of the post (followed by BOT)
* **Color of message indicator (#000000):** The color of the bar on the left side of the post. HEX (html) formatted
* **Icon URL for bots thumbnail (optional):** An optional icon that will be used as the posts author avatar image.
* **Text introducing the new question:** This text will be shown in the post right before the questions content.
* **Text introducing the new question:** If you specify a list of tags, only questions marked with those tags will be postet into the channel.