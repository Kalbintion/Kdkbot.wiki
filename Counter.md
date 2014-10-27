**counters** is a core command found within Kdkbot. Counters are often paired with custom [Commands](/Kalbintion/Kdkbot/wiki/Commands) to allow increasing values in a command without modifying the command to manually increment the number in the message.

## Syntax
counter &lt;new &lt;name> [value] | &lt;delete|remove> &lt;name> | &lt;+|add> &lt;name> [value] | &lt;-|sub> &lt;name> [value] | &lt;*|mult> &lt;name> &lt;value> | &lt;/|divide> &lt;name> &lt;value> | &lt;=|get> &lt;name>>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* counter new &lt;name> [value]
* counter delete &lt;name>
* counter remove &lt;name>
* counter + &lt;name> [value]
* counter add &lt;name> [value]
* counter - &lt;name> [value]
* counter sub &lt;name> [value]
* counter * &lt;name> &lt;value>
* counter mult &lt;name> &lt;value>
* counter / &lt;name> &lt;value>
* counter divide &lt;name> &lt;value>
* counter = &lt;name>
* counter get &lt;name>

## New
_counter new_ will add a new counter to keep track of. It expects a _name_ of the counter and will start at 0 if no _value_ is provided.

## Delete & Remove
_counter delete_ and _counter remove_ will remove a given counter by _name_

## Add (+)
_counter +_ and _counter add_ will increment a given counter by _name_ by 1 unless a _value_ is provided.

## Sub (-)
_counter -_ and _counter sub_ will decrement a given counter by _name_ by 1 unless a _value_ is provided.

## Mult (*)
_counter *_ and _counter mult_ will multiply a given counter by _name_ by _value_.

## Divide (/)
_counter /_ and _counter divide_ will divide a given counter by _name_ by _value_.

## Get (=)
_counter =_ and _counter get_ will respond with the value from the counter by _name_

## Custom Command Usage
Counters can be used within custom [Commands](/Kalbintion/Kdkbot/wiki/Commands) by providing a [percent-arg](/Kalbintion/Kdkbot/wiki/Commands#percent-args) with the correct counter name. For example, a counter with name _countex_ would be inserted in a custom commands message by using %CNTR:countex%