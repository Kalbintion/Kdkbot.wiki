**giveaway** is a core command found with Kdkbot. This command is the basis of starting and stopping a giveaway in a channel.

## Syntax
giveaway &lt;start> &lt;keyword> | &lt;pick> [n] | &lt;stop> | &lt;reset> | &lt;add> &lt;user> | &lt;remove> &lt;user>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* giveaway start keyword
* giveaway pick [n]
* giveaway stop
* giveaway reset
* giveaway add user
* giveaway remove user

## Start
_giveaway start keyword_ is the way to start a giveaway in a channel. _keyword_ is replaced by what the user wants to use for the entry word. This word can appear anywhere in a users message to enter the giveaway.

## Pick [n]
_giveaway pick n_ is the way to pick a winner from a giveaway. This command can be used while the giveaway is still active. If no number is supplied, it will pick 1 winner. If _n_ is supplied then it will attempt to pick _n_ winners for the giveaway. If _n_ is larger than the number of entrants, it is instead all entrants who entered.

Note that if a giveaway isn't restarted then the winner(s) will still be in the list and may be picked again.

## Stop
_giveaway stop_ is the way to stop a giveaway in a channel. This will prevent further entrants from entering into the giveaway pool.

## Reset
_giveaway reset_ is used to reset the entrants from a giveaway if there is an active giveaway, in which users will have to re-enter. If it isn't active it will reset the keyword and the entrants list.

## Add
_giveaway add user_ is usable only by the channel operator, or permission level 5. This command manually adds _user_ to the giveaway pool list.

## Remove
_giveaway remove user_ is usable only by the chanel operator, or permission level 5. This command manually removes _user_ from the giveaway pool list.