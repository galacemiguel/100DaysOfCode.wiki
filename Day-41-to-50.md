### Day 41
[Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)

Not too sure how to feel after that one. 🤔

My working solution came out as _O(n log m),_ but it could have been done in _O(n + m)_ with the use of sets. This is because Array to Set conversion will take _O(n)_ time _(O(n + m)_ for two arrays), but then set lookups can be done in constant time _(O(1))_ because they are implemented with a hash table. Of course. The problem being under Binary Search did throw me off though so I thought that had to be incorporated somehow. Although I should have realized it could have been done quicker this way. At least now I know. Sets (can) have constant lookup!

### Day 42
[Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

Glad to see I learned from the optimal solution from last time!

More or less the same technique, but with the direct use of a hash and not sets. This method is a prime example of [the Space–time tradeoff](https://en.wikipedia.org/wiki/Space%E2%80%93time_tradeoff) though, so resorting to it when memory is limited won't always work.

### Day 43
[Two Sum II - Input array is sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

I couldn't stop myself from grinning when I saw that this would be my problem for the day. 😁

Have actually already been asked to whiteboard this at an interview. And the long and short of it is I made it out alive and it was the best internship experience ever! :joy: But regarding the problem itself, the naive way to do it – and my first instinct during the interview – would be an _O(n²)_ solution. There is, however, a way to do it in _O(n)_ time with two pointers and the right conditionals. This is what I implemented here!