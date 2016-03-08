**filters** is a core command found within Kdkbot. Filters are ways to handle chat messages automatically that may not be command based. This is useful for automatically purging people under the age of 18, banning sensitive words, warning, etc.

## Syntax
filter &lt;&lt;new> &lt;type> &lt;name> &lt;regex> | &lt;remove> (&lt;index> | &lt;name>) | &lt;view> (&lt;index> | &lt;name>) &lt;value> | &lt;edit> (&lt;index> | &lt;name>) &lt;value> &lt;new_value> | &lt;save> | &lt;reload> | &lt;size>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* filter &lt;new> &lt;type> &lt;name> &lt;regex>
* filter &lt;remove> (&lt;index> | &lt;name>)
* filter &lt;view> (&lt;index> | &lt;name>) &lt;value>
* filter &lt;edit> (&lt;index> | &lt;name>) &lt;value> &lt;new value>
* filter &lt;save>
* filter &lt;reload>
* filter &lt;size>

# New
_filter new_ will create a new filter with a given human readable _name_ with type _type_ (See Type for more information) and regular expression (_regex_).

# Remove
_filter remove_ will remove an already created filter with a given _name_ or _index_.

# View
_filter view_ will show the information of a filter with the given _name_ or _index_ for the given _value_ (See Value for more information)

# Edit
_filter edit_ will edit the information of a filter with the given _name_ or _index_ for the given _value_ with the _new value_

# Save
_filter save_ has not yet been implemented but will manually save the filter list. This is done automatically and should not be needed.

# Reload
_filter reload_ has not yet been implemented but will manually reload the filter list. This is initially loaded on bot startup and shouldnt be necessary.

# Size
_filter size_ will return the total number of filters for the channel.

# Type
There are certain _type_s of filters. These types are specified by using a number or a word.
* 0 _OR_ none - Will do nothing if the filter is hit. This is useful for storing an inactive filter if its needed later on.
* 1 _OR_ purge - Will purge a users chat from the channel. Note: This requires the bot to have chat moderator
* 2 _OR_ timeout - Will timeout a user from the channel for the default 10 minutes. Note: This requires the bot to have chat moderator.
* 3 _OR_ ban - Will ban user from the channel. Note: This requires the bot to have chat moderator.
* 4 _OR_ message - Similar to _none_, but will send a message to the channel if this filter type is triggered.

# Value
The _value_ for filters are as follows:
* type - Shows the type (See above section)
* regex - Shows the regular expression
* info - Shows the message associated with a filter. All filters can have a message associated with it, however it will not send one without being of _Type message_