### Day 41
[Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)

Not too sure how to feel after that one. 🤔

My working solution came out as _O(n log m),_ but it could have been done in _O(n + m)_ with the use of sets. This is because Array to Set conversion will take _O(n)_ time _(O(n + m)_ for two arrays), but then set lookups can be done in constant time _(O(1))_ because they are implemented with a hash table. Of course. The problem being under Binary Search did throw me off though so I thought that had to be incorporated somehow. Although I should have realized it could have been done quicker this way. At least now I know. Sets (can) have constant lookup!