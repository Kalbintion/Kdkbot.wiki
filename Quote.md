***quote*** is a basic command found in any channel Kdkbot is a part of.

## Syntax
* quote &lt;get &lt;index> | add &lt;message> | remove &lt;index> | save | reload | random | &lt;count | amount>>

Because the above can be a bit complicated in understanding, here are the individual sub-command formats:
* quote get &lt;index>
* quote add &lt;message>
* quote remove &lt;index>
* quote save
* quote reload
* quote random
* quote &lt;count | amount>

## Get
**quote get** will retrieve a quote at a specified given **index** and send it to the channel requested from.

## Add
**quote add** will add a new quote to the channel's quote list with a given **message**

## Remove
**quote remove** will remove a quote from the channel at a given **index**

## Random
**quote random** will send a random quote from the channel's quotes to the channel.

## Count/Amount
**quote count** or **quote amount** will return the total number of quotes for a given channel

## Save / Reload
**quote save** and **quote reload** go hand-in-hand together. These two commands should never be necessary but are available to manually save and reload a channels quote list.

## List
**quote list** is a yet to be implemented command that will send the quote list to pastebin.com (if necessary) and then send the link in the channel so a full quote list can be viewed.