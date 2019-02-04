There are two created messages.

1. **PwmInput.msg**

`int16 rightInput`

`int16 leftInput`

The two inputs can take any integer value in their range, one for each wheel. The botInputOutput.py (BIO Code) will first restrict this from -255 to 255 and evaluate the direction in which each wheel should rotate depending on the sign of the input. Read the Wiki page on BIO Code for more details. 

2. **encoderData.msg**

`float64 interval`

`uint32 encoderR`

`uint32 encoderL`

`bool chksum`

_interval_ gives the time between two subsequent readings of the encoder position. _encoderX_ denotes the count of how much each wheel has rotated. _chksum_ is used to accept the current encoderData value depending on whether the check is satisfied or not. It is calculated as follows-

Since the BIO Code receives single bytes serially and each of encoderR and encoderL can store upto two bytes of  data, four bytes of data come over the serial. The sum of these four bytes and it's modulus with 256 gives us the chksum. 

`sum=ord(encoderRightHighBit)+ord(encoderRightLowBit)+ord(encoderLeftHighBit)+ord(encoderLeftLowBit)`

`encoder.chksum=ord(chksum)==sum%256`

If encoder.chksum is 1 we accept the encoder data.