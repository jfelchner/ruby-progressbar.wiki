| Method | Description |
| ------ | ----------- |
| `#increment` | Will advance the bar's progress by `1` unit.  This is the main way of progressing the bar. |
| `#decrement` | Will retract the bar's progress by `1` unit. |
| `#progress&nbsp;+=` | Will allow you to increment by a relative amount. |
| `#progress&nbsp;-=` | Will allow you to decrement by a relative amount. |
| `#progress&nbsp;=` | Will set the bar's progress to whatever value you would like.<br><br>_Note: This will likely mess up your estimated time if you're using it._ |
| `#total=` | Will change the total number of items being processed by the bar.<br><br>This can be anything (even `nil`) but cannot be less than the amount of progress already accumulated by the bar. |

Animated:

![Changing Progress Animation](http://kompanee-public-assets.s3.amazonaws.com/readmes/ruby-progressbar-changing-progress-2.gif)