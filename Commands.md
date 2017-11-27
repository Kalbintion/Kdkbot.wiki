**commands** is a core command found with Kdkbot. This command is the basis for adding additional custom string commands from channel to channel.

## Syntax
commands &lt;new &lt;trigger> &lt;rank> &lt;message> | edit &lt;trigger> &lt;method &lt;new value>> | remove &lt;trigger> | list [rank] | view &lt;trigger> &lt;method>>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* commands new &lt;trigger> &lt;rank> &lt;message>
* commands edit &lt;trigger> &lt;method> &lt;new value>
* commands view &lt;trigger> &lt;method>
* commands remove &lt;trigger>
* commands list [c | custom] [rank]

## New
_commands new_ is a way to add additional commands to a particular channel. This command expects a trigger word, a rank, and the message. A _trigger_ word is the command text that will cause the message to show, assuming a user is of at least the provided _rank_.

The _message_ can consist of various percent-args that will expand into variable amounts of content. See [Percent-Args](#percent-args) for more details.

## View
_commands view_ is a way to see a commands values without having to have the preknowledge of what they are. It expects the commands _trigger_ word to know which command to look at. From there, it expects one of the keywords: _level_, _message_, or _available_ to indication which option to send information for.

## Edit
_commands edit_ is a way to edit existing commands for a particular channel. It expects the commands _trigger_ word to know which command to edit. From there, it expects one of the keywords: _level_, _message_, _available_, or _trigger_ to indicate which option to change and an appropriate value after it.

* _rank_ expects a numerical value, that can be anywhere from -2 billion to 2 billion.
* _message_ expects a string associated with it. See the [new](#new) section for more information.
* _available_ expects a boolean value that indicates whether this command is available (_true_) or not available (_false_)
* _trigger_ expects a new command trigger word

## Remove
_commands remove_ is a way to remove custom commands from a particular channel. It expects the commands _trigger_ word to know which command to remove. Please note that this command will not work on removing core commands, or commands you do not have the rank to remove.'

**Warning**: While the user may not have permission to remove a command, they may edit the command to reduce the required rank to something that then permits them to remove the command. This is intended behavior and will not be modified. Be wary of what information is presented in higher-ranked commands and what their actions may hold for users who exploit this mechanic

## List
_commands list_ is a way to display available commands for a particular channel. This list is valid **only** for the person who used the command unless a rank is provided to list the available commands for. To specify only custom commands to be shown, which removes the **core** and **default** commands from the list, use _commands list custom_ or _commands list c_. 

A rank may be specified afterwards to only show commands at a particular rank. (ie: _commands list 3_ or _commands list c 3_) A rank of "*" can be supplied to show all commands in a particular channel. Be aware that this can cause a massive amount of chat spam depending on the number of commands!

## Percent-Args
Percent-Args is a method in which to include non-static information within custom commands. Their syntax is styled around the Windows Batch Variable system and those familiar with that system should feel at home with these.

For more information, see the main article: [Percent-Args](../Percent-Args)

## Examples
These are some examples of how the _commands_ command works under various scenarios. Note that these commands could be sequentially sent to a channel to see each one take effect before the final line removing the example _helloworld_ commmand used in the examples.

* commands new helloworld 0 Hello Everyone!
* commands edit helloworld message Hello Everybody!
* commands edit helloworld rank 2
* commands view helloworld message
* commands view helloworld rank
* commands remove helloworld