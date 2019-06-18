### Day 61

Moving over to a group of problems on stacks now. And the first order of business was to simply write one!

There was an additional requirement though to implement a `getMin` function for returning the smallest element in the stack in constant time. This and the whole stack implementation were quite easy to do. I just had an underlying list structure and exposed methods operating on it as if it were a stack.

I managed to achieve the constant time `getMin` requirement by also keeping record of the least element before every push, so I would also have had a stack of the complete history of the least element. This allowed for constant time operations across the board, but would surely bloat memory consumption.

### Day 62

Fell off a bit and hoping to get back on track.

Guess the 100 Days of Code Gods knew that and threw me a bone today because [the problem](https://leetcode.com/problems/valid-parentheses/) was really easy! 😂 Was just a balanced parenthesis-type problem easily solved with the use of a stack. Not really much to say beyond that! Determined to continue tomorrow! 💪

### Day 63

New problem again today and this one is quite an interesting one!

It's called [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) and it is asking, given an input array of daily temperatures, say `[21, 26, 19, 28, 29, 25, 26]` that we return an array that will identify how many days we will need to wait for a hotter day. For example, the array earlier will yield an answer of `[1, 2, 1, 1, 0, 1, 0]`. (Zeros will fill out the rest of the array if no future day is hotter.)

I had a draft answer and had already begun translating it into code, but I soon realized that it would be insufficient. I think I now know though how to fix it. I need to put my stack to better use to keep track of days that can be filled in at every iteration. Will refine my solution next!