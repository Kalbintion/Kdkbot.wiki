**Warning: This command is not fully implemented**

**forward** or **fwd** is a channel operator only core command found with Kdkbot. This command is designed to permit channel operators to forward chat between them.

## Syntax
forward &lt;to &lt;channel> | accept | prefix &ltformat>>>

Since the above can be a bit annoying to decipher, the syntax for each sub-command is as follows:
* forward to &lt;channel>
* forward accept
* forward prefix &lt;format>

## To
_forward to_ sends a request to a given channel to be accepted as a forwarded to channel.

## Accept
_forward accept_ accepts a request from a requested channel.

## Prefix
_forward prefix_ changes the prefixed message to all forwarded messages. By default it is "%USER%: "

For formatting this, please see See [Percent-Args](Commands#percent-args)