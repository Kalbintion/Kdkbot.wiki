***timers*** is a basic command found in any channel Kdkbot is a part of. timer's are used to repeat messages in a channel on a given interval.

## Syntax
* timer new &lt;id> &lt;delay> &lt;message> | remove &lt;id> | edit &lt;id> &lt;message>

## New
<tt>timer new id delay message</tt> will create a new message timer with an id of <tt>id</tt> and a delay of <tt>delay</tt> seconds sending the <tt>message</tt> provided to the channel. See the **Edit** section for more settings.

## Remove
<tt>timer remove id</tt> will remove a timer based on <tt>id</tt>.

## Edit
_timer edit_ will edit a timer based on _id_'s _message_. If any flags are specified as mentioned below, they will need to be met before a message will be seen in a channel. If multiple of them are set, the timer will require all of them to be met before it is sent.

#### Requiring Live
This is enabled by default of all timers, however if you wish to disable/enable, use the command <tt>timer edit &lt;id> needslive true/false</tt>

#### Requiring Certain # of Messages
Use <tt>timer edit &ltid> msgcount ###</tt> to change the amount of messages required per cycle for it to be sent. Set <tt>###</tt> to 0 to remove requirement. Note: If this setting is set to 5, and only 3 messages are sent within the time frame only, then the message will not be sent and require 5 messages to be sent within the next cycle. That is to say it resets the amount of messages received every cycle. Done to prevent spam when chat gets quiet at certain points.

#### Requiring Certain Game
Use <tt>timer edit &ltid> reqgame game_name</tt> to change the name of the game required for the message to be sent. Leave <tt>game_name</tt> empty to remove the restriction.