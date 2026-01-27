It is widely used for encoding

#### What does it do?
It takes a sequence of bits , for example
`00110011`

And split them in chunks of 6

Before -> `00110011 00110011`
After -> `001100 110011 0011`

Easy.

The bits can be an image, or even plain text, if it is plain text, then it takes the ascii bits representation of all the characters, and then it splits it in chuncks of 6.

#### ascii-strict
An encoded message in ascii, only use alphanumeric values of ascii,then, if we need to transfer data in a channel that doesn't allow special characters, base64 is a useful option.

#### padding
What happens if the message is not a multiple of 6?, if we need extra characters to decode the message, well we use '=' characters for filling empty spaces.

#### [[hexdump]]
