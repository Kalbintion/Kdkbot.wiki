**filters** is a core command found within Kdkbot. Filters are ways to handle chat messages automatically that may not be command based. This is useful for automatically purging people under the age of 18, banning sensitive words, warning, etc.

## Syntax
filter &lt;&lt;new> &lt;type> &lt;regex> | &lt;remove> &lt;index> | &lt;view> &lt;index> &lt;value> | &lt;edit> &lt;index> &lt;value> &lt;new_value> | &lt;save> | &lt;reload> | &lt;size>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* filter &lt;&lt;new> &lt;type> &lt;regex>
* filter &lt;remove> &lt;index>
* filter &lt;view> &lt;index> &lt;value>
* filter &lt;edit> &lt;index> &lt;value> &lt;new value>
* filter &lt;save>
* filter &lt;reload>
* filter &lt;size>

# New
_filter new_ will create a new filter with a given _type_ (See Type for more information) and regular expression (_regex_).

# Remove
_filter remove_ will remove an already created filter with a given _index_.

# View
_filter view_ will show the information of a filter with the given _index_ for the given _value_ (See Value for more information)

# Edit
_filter edit_ will edit the information of a filter with the given _index_ for the given _value_ with the _new value_

# Save
_filter save_ has not yet been implemented but will manually save the filter list. This is done automatically and should not be needed.

# Reload
_filter reload_ has not yet been implemented but will manually reload the filter list. This is initially loaded on bot startup and shouldnt be necessary.

# Size
_filter size_ will return the total number of filters for the channel.