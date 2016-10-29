##### **Note: This is an internal system not designed for end users, for a list of commands see [[Commands]] or [[Command Reference]]**

Master commands are commands that are tied to a single username, by default it is Kalbintion, these commands can only ever be ran by this person, which can be assigned via the [[Settings]].cfg file, and are used for joining, leaving, and doing other channel management commands as well as offering features that may not be fully developed and are currently in testing phases.

### debug enable/disable
_debug enable/disable_ will enable/disable console output debug messages used in aiding the bots development cycle.

### msgdupe
_This system will be replaced by the "Forwaders" system eventually._

_msgdupe #channel1 #channel2_ will duplicate messages received in #channel1 and send them to #channel2. The # character is required.

### msgdupeto
_This system will be replaced by the "Forwaders" system eventually._

_msgdupeto #channel1_ is similar to the msgdupe master command, but will instead send messages from the channel it received this command from to #channel1. The # character is required.

### msgbreakall
_This system will be replaced by the "Forwaders" system eventually._

_msgbreakall_ takes no arguments and will remove all message duplicators that are active.

### stop
_stop_ will cause the bot to stop running with an exit code of 0

### echo
_echo <whatever>_ will simply send <whatever> back to the channel

### echoto
_echoto #channel <msg>_ will send <msg> to #channel. The # character is required.

### echotoall
_echotoall <msg>_ will send <msg> to all channels the bot is present in. This is only ever used in extreme emergencies where the bot may have gone haywire while being developed.

### color
_color <color>_ will change the bots username color to the provided <color>

### status
_status_ will send a tweet out using the Twitter implementation with the given information. This does not check character limit nor does it do anything explicitly with anything over the character limits. This is handled by Twitter4J.

### ram?
_ram?_ will send to the chat the estimated amount of memory used by the bot.

### gc
_gc_ will suggest two garbage collections be done by the java GC using System.gc();