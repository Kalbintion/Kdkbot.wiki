**commands** is a core command found with Kdkbot. This command is the basis for adding additional custom string commands from channel to channel.

## Syntax
commands &lt;new &lt;trigger> &lt;rank> &lt;message> | edit &lt;trigger> &lt;method &lt;new value>> | remove &lt;trigger> | list [rank] | view &lt;trigger> &lt;method>>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* commands new &lt;trigger> &lt;rank> &lt;message>
* commands edit &lt;trigger> &lt;method> &lt;new value>
* commands view &lt;trigger> &lt;method>
* commands remove &lt;trigger>
* commands list [rank]

## New
_commands new_ is a way to add additional commands to a particular channel. This command expects a trigger word, a rank, and the message. A _trigger_ word is the command text that will cause the message to show, assuming a user is of at least the provided _rank_.

The _message_ can consist of various percent-args that will expand into variable amounts of content. See [Percent-Args](#percent-args) for more details.

## View
_commands view_ is a way to see a commands values without having to have the preknowledge of what they are. It expects the commands _trigger_ word to know which command to look at. From there, it expects one of the keywords: _level_, _message_, or _available_ to indication which option to send information for.

## Edit
_commands edit_ is a way to edit existing commands for a particular channel. It expects the commands _trigger_ word to know which command to edit. From there, it expects one of the keywords: _level_, _message_, _available_, or _trigger_ to indicate which option to change and an appropriate value after it.

* _level_ expects a numerical value, that can be anywhere from -2 billion to 2 billion.
* _message_ expects a string associated with it. See the [new](#new) section for more information.
* _available_ expects a boolean value that indicates whether this command is available (_true_) or not available (_false_)
* _trigger_ expects a new command trigger word

## Remove
_commands remove_ is a way to remove custom commands from a particular channel. It expects the commands _trigger_ word to know which command to remove. Please note that this command will not work on removing core commands, or commands you do not have the rank to remove.'

**Warning**: While the user may not have permission to remove a command, they may edit the command to reduce the required rank to something that then permits them to remove the command. This is intended behavior and will not be modified. Be wary of what information is presented in higher-ranked commands and what their actions may hold for users who exploit this mechanic

## List
_commands list_ is a way to display available commands for a particular channel. This list is valid **only** for the person who used the command unless a rank is provided to list the available commands for.

## Percent-Args
Percent-Args is a method in which to include non-static information within custom commands. Their syntax is styled around the Windows Batch Variable system and those familiar with that system should feel at home with these.

This is a list of the percentage arguments that can be used in the _message_ portion for a custom command.

* %USER% &#8212; Replaces this with the user name of the person who used command
* %CHAN% &#8212; Replaces this with the current channel name this command is used in
* %LOGIN% &#8212; Replaces this with the login name of the person who used command. Often will produce identical results to %USER%
* %HOSTNAME% &#8212; Replaces this with the hostname of the person who used command. Often will be the text _%USER%.tmi.twitch.tv_.
* %ARGS% &#8212; Replaces this with the text after the command
* %ARGS:_index_% &#8212; Replaces this with the argument matching _index_. Commands are split into separated arguments by spaces. i.e: "examplecommand this is a set of arguments" gives %ARGS:1% the word "this" and %ARGS:6% the word "arguments"
* %CNTR:_name_% &#8212; Replaces this with a counters value given by _name_. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %RND% &#8212; Replaces this with a random number from -2 billion to 2 billion.
* %RND:_max_% &#8212; Replaces this with a random number from 0 to _max_.
* %RND:_min_,_max_% &#8212; Replaces this with a random number from _min_ to _max_.
