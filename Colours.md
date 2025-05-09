BetterLoadingScreen always loads colours as hexidecimal values. Generally these should be 6 digit values, as you won't get useful results with too many or too few digits.

The first 2 digits are interpreted as red, the second two as green, and the third/last two as blue.

For example:

* `FF0000` is fully bright red
* `00FF00` is fully bright green
* `0000FF` is fully bright blue
* `000000` is full black
* `FFFFFF` is full white
* `010000` is very slightly (0.3%) more red than completely black (but is almost unnoticeable) 
* `100000` is about 6% more red than completely black.

You should probably use a colour picker tool (like what [duckduckdo](https://duckduckgo.com/?t=lm&q=colour+picker&ia=answer) or [google](https://www.google.com/search?q=colour+picker) and then use the `HEX` or `#` value).