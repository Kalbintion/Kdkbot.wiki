**Note:** _This page is dedicated to listing out basic help for commands to get people started with kdkbot quickly. For more in-depth and detailed information about a particular command, please visit that commands page directly where extensive information on it will be given._

_Kdkbot_ by default uses the exclamation mark character (!) and comes with commands that are only able to be used to people with a rank of 1 or higher. These can be changed through either the [[Channel]] command settings or by using the [[Commands]] command.

# Channel Settings
###### Changing command prefix
* <tt>channel commandPrefix something</tt> will change the command prefix (default !) to <tt>something</tt>.

###### Enable/Disable the bot
* <tt>channel commandProcessing true/false</tt> will enable (<tt>true</tt>) or disable (<tt>false</tt>) the bot in the channel, the channel command will still work.

# Giving Users Permission
In order to give users in the channel permission, the <tt>perm</tt> command is needed and is required to allow users to use any command that does not have a rank of 0 or lower. This command is similar to other bots that have a <tt>regular</tt> command.

###### Give a user permission:
* <tt>perm set someone 3</tt> will give <tt>someone</tt> level 3 permission with the bot.

###### Check a users permission level:
* <tt>perm get someone</tt> will tell, in chat, what <tt>someone</tt>'s permission level with the bot is.

# Custom Commands
There is a lot of information for custom commands on the [[Commands]] page, and have a lot of flexibility in them on what they can do. For detailed information, do visit the [[Commands]] page.

###### Adding a Basic Command:
* <tt>commands new something 0 some message</tt> will create a new custom command that will be available to everyone (that 0), triggered by <tt>something</tt> and will send to the chat <tt>some message</tt>.

**Example:**
To create a command that links to your patreon page, use the following:
* <tt>commands new patreon 0 You can support the stream by subscribing on patreon! patreon.com/Kalbintion</tt>
* * will create a command that is triggered with <tt>!patreon</tt>, being available to everyone (<tt>0</tt>), and sending the message <tt>You can support the stream by subscribing on patreon! patreon.com/Kalbintion</tt>

###### Removing a command:
* <tt>commands remove something</tt> will remove the command that is triggered by _something_.

**Example:**
To remove the patreon command, as created in the **Adding a Basic Command** example, use the following:
* <tt>commands remove patreon</tt>