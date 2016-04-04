**Note:** _This page is dedicated to listing out basic help for commands to get people started with kdkbot quickly. For more in-depth and detailed information about a particular command, please visit that commands page directly where extensive information on it will be given._

_Kdkbot_ by default uses the pipe character (|) typically located above the enter key or next to the **]** key on US keyboards and comes with commands that are only able to be used to people with a rank of 1 or higher. These can be changed through either the [[Channel]] command settings or by using the [[Commands]] command.

# Channel Settings
###### Changing command prefix
* **channel commandPrefix something** will change the command prefix (default |) to _something_.

###### Enable/Disable the bot
* **channel commandProcessing true/false** will enable (_true_) or disable (_false_) the bot in the channel, the channel commands will still work.

# Giving Users Permission
In order to give users in the channel permission, the **perm** command is needed and is required to allow users to use any command that does not have a rank of 0.
###### Give a user permission:
* **perm set someone 3** will give _someone_ level 3 permission with the bot.

###### Check a users permission level:
* **perm get someone** will tell, in chat, what _someone_'s permission level with the bot is.

# Custom Commands
There is a lot of information for custom commands on the [[Commands]] page, and have a lot of flexibility in them on what they can do. For detailed information, do visit the [[Commands]] page.

###### Adding a Basic Command:
* **commands new something 0 some message** will create a new custom command that will be available to everyone (that 0), triggered by _something_ and will send to the chat _some message_.

###### Removing a command:
* **commands remove something** will remove the command that is triggered by _something_.