## Percent-Args
Percent-Args is a method in which to include non-static information within custom commands. Their syntax is styled around the Windows Batch Variable system and those familiar with that system should feel at home with these.

This is a list of the percentage arguments that can be used in the _message_ portion for a custom command.

* %CMD:_cmd_% &#8212; Replaces this with the custom _cmd_ text.
* %USER% &#8212; Replaces this with the user name of the person who used command
* %CHAN% &#8212; Replaces this with the current channel name this command is used in
* %LOGIN% &#8212; Replaces this with the login name of the person who used command. Often will produce identical results to %USER%
* %HOSTNAME% &#8212; Replaces this with the hostname of the person who used command. Often will be the text _%USER%.tmi.twitch.tv_.
* %ARGS% &#8212; Replaces this with the text after the command
* %ARGS:_index_% &#8212; Replaces this with the argument matching _index_. Commands are split into separated arguments by spaces. i.e: "examplecommand this is a set of arguments" gives %ARGS:1% the word "this" and %ARGS:6% the word "arguments"
* %CNTR:_name_% &#8212; Replaces this with a counters value given by _name_. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %CNTR++:_name_% &#8212; Replaces this with a counters value given by _name_, and then increments the counter by one. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %++CNTR:_name_% &#8212; Replaces this with a counters value given by _name_ after incrementing the counter by one. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %CNTR--:_name_% &#8212; Replaces this with a counters value given by _name_, and then decrements the counter by one. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %--CNTR:_name_% &#8212; Replaces this with a counters value given by _name_ after decrementing the counter by one. See [Counter](/Kalbintion/Kdkbot/wiki/Counter) for more information
* %RND% &#8212; Replaces this with a random number from -2 billion to 2 billion.
* %RND:_max_% &#8212; Replaces this with a random number from 0 to _max_.
* %RND:_min_,_max_% &#8212; Replaces this with a random number from _min_ to _max_.
* %LEET:_text_% &#8212; Replaces the supplied text with its leet equiavelents.
* %FLIP:_text_% &#8212; Flips text to be upside-down.
* %HASH:_text_,_type_% &#8212; Hashes a given _text_ in a given formatted hash algorithm
* %REVERSE:_text_% &#8212; Reverses the given _text_
* %PICK:_item1_,_item2_,...% &#8212; Picks a random element from the comma-separated text list.
* %CHANUSER% &#8212; Replaces this with a random username from the channel. _Note: Will include all people in chatroom, regardless of viewing status, following, subscriber, donator, etc_
* %CHANUSER:_index% &#8212; Replaces this with a username from the channel with index _index_
* %JOIN:_text_,_separator_,_join_% &#8212; combines the _text_, splitting it based on its _separator_ and then combining its _join_ value.
* %UPPER:_text_% &#8212; Replaces the supplied _text_ in its all uppercase form.
* %LOWER:_text_% &#8212; Replaces the supplied _text_ in its all lowercase form.
* %PAGETITLE:_url_% &#8212; Returns a given _url_s page title.
* %WFM:_thing_% &#8212; Returns the current price of an item from Warframe through the Warframe.market website
* %WFS:_type_,_base_,_baseLevel_,_currentLevel_% &#8212; Scales up the stats based on the Warframe formulas.
* %GAME:_user_% &#8212; Returns the game found on Twitch for a given username that they last had marked
* %TITLE:_user_% &#8212; Returns the stream title found on Twitch for a given username that they last had marked
* %SEQ:_id_,_item_,_item_,...% &#8212; Returns one of the provided _items_ sequentially and stores the current sequential message on the provided _id_. Do not use the same _id_ twice or unexpected behaviour may occur.

### Percent-Args Nesting
Nesting of Percent-Args is possible, however there is a specific order in which these are processed and can severely impact the outcome of the message. Some care has been taken into consideration of which would be best and when to process, but not all instances are available. The order in which the percent-args are processed are:
* %USER%
* %CHAN%
* %LOGIN%
* %HOSTNAME%
* %ARGS%
* %CMD:_cmd_%
* %ARGS:_index_%
* %CNTR:_name_%
* %CNTR++:_name_%
* %CNTR--:_name_%
* %RND%
* %RND:_max_%
* %RND:_min_,_max_%
* %CHANUSER%
* %CHANUSER:_index_%
* %UPPER:_text_%
* %LOWER:_text_%
* %SEQ:_id_,_item_,_item_,...%
* %LEET:_text_%
* %FLIP:_text_%
* %HASH:_text_,_type_%
* %REVERSE:_text_%
* %PICK:_list_%
* %JOIN:_list_,_seperator_,_join_%
* %PAGETITLE:_url_%
* %WFM:_item_%
* %WFS:_type_,_base_,_level_,_current level_%
* %GAME:_user_%
* %TITLE:_user_%

If nesting them are desired, please keep in mind that whatever the output may be from the previous operation is what will be sent to the next operation. Some operations cannot be nested properly due to the fact that they require additional information and will instantly assume the % following a : is the end of the percent-arg. See examples below for some ideas.

Examples:
* %UPPER:%LOWER:_some text here_%% will result in a message saying "LOWER:_some text here_%%" &#8212; This issue is due to a parsing related problem which stems from a procedural parsing system
* %LOWER:%UPPER:_some text here_%% will result in a message saying "_some text here_"
* %UPPER:%ARGS%% will result in a message saying "%ARGS%" (%ARGS% is what is supplied by a user)
* %ARGS:%ARGS%% will result in the same message being repeated _if and only if_ the message is "1" - fails to show anything in any other case
* %CNTR:%ARGS%% will return a counter value for the given message. Will not show anything if the supplied counter doesnt exist.