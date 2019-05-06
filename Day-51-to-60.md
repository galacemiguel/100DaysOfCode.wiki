### Day 51

Will today begin moving away from highlighting whether or not I completed a problem since [I have found it to negatively impact my progress](https://github.com/galacemiguel/100DaysOfCode#2-trusting-the-process-).

Anyway, beginning this new half century with a review on stacks and queues. Had taken them up formally in college as a sophomore, but would like to refresh and solidify my learning by taking on this new set of problems. First read about the differences between stacks and queues, then saw a sample queue implementation. The discussion then moved to the limitation of that implementation and how it could be resolved with a circular queue. The circular queue, by comparison, allows us to take advantage of each unused space in the underlying array.

The implementation was fairly easy. Figuring out how to determine if the queue was full was the only challenge because I didn't want to rely on having to maintain a counter for the length of the queue (did it instead through modulo).

The circular queue implementation is flawed as well though in the sense that we are limited to a queue of size _n_ on declaration. I remember though that we can also work around that problem with a linked-list implementation – which again, unfortunately, has its own drawbacks. 😅

### Day 52

Trying more of a time-based approach now since that will be easier to commit to. I did find myself watching the time though, but I think that might have been because I only managed to get to this in the evening, so my drowsiness wanted to get it over with already.

Began with a word on the relationship between queues and breadth-first search, which I had already encountered in the previous module, then was presented with a sample implementation, and eventually, [a problem](https://leetcode.com/problems/number-of-islands/). It had me thinking at first, but I was able to see not long after how BFS could be applied to arrive at a solution. I have been able to get most of it into code, but am still failing some custom test cases. Might not have been able to translate it 100% yet. Will continue work the next day.

### Day 53

Turns out I was missing some edge cases in the solution I had thought up. I forgot to account for having to push cells to the queue which were to the left or above the current cell. I thought it wouldn't be necessary, but apparently it matters for cases like:

```
1 0 1 1 1
1 0 1 0 1
1 1 1 0 1
```

I **think** I have all my bases covered now though. Still haven't passed all test cases yet unfortunately. Getting a time limit exceeded error. Python is really quite slow unfortunately. And it doesn't help that LeetCode doesn't adjust the time limits per language. I might try implementing the same solution tomorrow in Java get a faster time. Not really sure if there's an algorithm that would be an order of magnitude less than BFS to help otherwise.