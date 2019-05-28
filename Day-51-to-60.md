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

### Day 54

Apparently just rewriting my solution in Java wasn't enough for that one test case! I also had to do away with having to serialize and decode ordered pairs for storage and retrieval from the set and queue required by my solution. That was what caused the bottleneck it turns out.

I was able to eliminate the need for serializing and decoding in the set by eliminating the set entirely. I initially needed the set to keep track of cells I had already visited, but the same could have been accomplished by just changing the value of cells before they were about to be enqueued from '1' to something like '*'. That would ensure they couldn't be enqueued again.

As for doing away with the serializing and decoding in the queue, I just needed to create a class for holding the respective `x, y` values of the pair. That `Pair` class could then be placed directly in the queue and its values could be retrieved just as easily.

Problem solved! 💪

### Day 55

Have begun [a new problem](https://leetcode.com/problems/open-the-lock/) and it seems to be another direct application of BFS. I think it's quite interesting how (effectively) the same problem can be reframed in different ways yet be grounded in the same solution. It's encouraging that the skills can be translated across problems quite easily.

I have begun writing my solution as well! Still not working yet though. I have a logic error somewhere. Feel like I'm quite close already though. Will crush those bugs tomorrow! 🐛

### Day 56

Still on the same problem, but calling it a day because I'm not getting into any kind of flow. Just kind of banging my head against the wall.

I need to take a step back and work on this when I'm not pressuring myself to complete it right away! Having a hard time because I know I need to finish a task at work. Will try again tomorrow when that's out of the way! Though I now know at least why exactly my solution isn't yet working. Just having a hard time figuring out when to increment my `turns` count. I think aside from that the algorithm is correct, so it should be solved after. :thinking:

### Day 57

Conceptually, I've figured out how to properly count `turns` – to store it in the queue along with its corresponding combination. I applied the solution to my Python code, but it is currently timing out – even for quite simple input. Again, not sure if this is cause Python is slow or my code could still be optimized (the latter I am sure of though). But right now I am assuming the former and so am first rewriting my solution in Java.

I've already done this multiple times for this problem set, so I'm wondering if I should always write in Java from the beginning. :thinking: It is quite frustrating though how verbose Java is compared to something like Python. Just wish there was a best of both worlds in terms of speed and conciseness.

### Day 58

Finally got to solve [Open the Lock](https://leetcode.com/problems/open-the-lock/)!

Turns out it wasn't a programming language thing. I just forgot to mark off all combinations I had already visited! 😅 It was that and one edge case for determining the impossibility of some input. I know that this solution can still be optimized somehow though because we are only blindly going through combinations (effectively by brute force). We could do better by following a heuristic that would tell us how close we are to our goal.

In non-technical terms – and if I remember my CS classes correctly – that would mean a function that could identify the "closeness" of one state to the solution versus that of another. It would guide us in choosing paths that would be closer to the target and that could potentially lead us to the answer faster than if we were to do it blindly (as is the case now).

### Day 59

Taking on [this problem](https://leetcode.com/problems/perfect-squares/) now!

Still just figuring out how to approach it. At this point I'm still not really sure. 😅 Have cooked up two ideas, but I don't think either will work. I guess I need to approach it more from a BFS point of view.

### Day 60

Solved it! Again was just another direct application of BFS as is suggested by the problem set.

Reframing it in my head to be just like the last problem really helped, but thinking of it in that way is not really the intuitive way of looking at it, so it took me a bit more time to solve. Interestingly though – and not surprisingly – there are other ways to solve it: one through dynamic programming, and another mathematically. The dynamic programming solution is quite interesting and I would like to try implementing it (maybe this weekend) as I don't really have much experience with DP.