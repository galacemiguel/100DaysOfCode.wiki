### Day 61

Moving over to a group of problems on stacks now. And the first order of business was to simply write one!

There was an additional requirement though to implement a `getMin` function for returning the smallest element in the stack in constant time. This and the whole stack implementation were quite easy to do. I just had an underlying list structure and exposed methods operating on it as if it were a stack.

I managed to achieve the constant time `getMin` requirement by also keeping record of the least element before every push, so I would also have had a stack of the complete history of the least element. This allowed for constant time operations across the board, but would surely bloat memory consumption.

### Day 62

Fell off a bit and hoping to get back on track.

Guess the 100 Days of Code Gods knew that and threw me a bone today because [the problem](https://leetcode.com/problems/valid-parentheses/) was really easy! 😂 Was just a balanced parenthesis-type problem easily solved with the use of a stack. Not really much to say beyond that! Determined to continue tomorrow! 💪