### Day 71

On to Day 2 of my HackerRank 30 Days of Code challenge (or Day 1 because in true programmer fashion they started counting from 0).

Again, still on [very basic challenges](https://www.hackerrank.com/challenges/30-data-types/problem). Just needed to read from standard input, perform some operations, then write to standard output. What did add some difficulty though was the language—as I opted to do it in C++—which I haven't touched in maybe 2 years. Glad to have done so though as I'd really like to brush up on my skills in that facet, so in that regard at least I am still learning.

Eager to start solving some actual problems though! Hopefully it picks up soon. 😅

### Day 72

It didn't look like the HackerRank 30 Days of Code challenge was picking up any time soon, so I sought some problems on my own!

Wanted to start off easy since I'm pretty rusty from the time I've spent off. 😅 But stuck with C++ for the additional challenge. I ended up taking on [the Sock Merchant problem](https://www.hackerrank.com/challenges/sock-merchant/problem), which was listed under their warm-ups. This one was as straightforward as problems will probably come here, and the difficulty really came more from dealing with C++ than the problem itself.

Still a step forward though! Will move on to something more challenging tomorrow!

### Day 73

Went for a [Medium difficulty problem](https://www.hackerrank.com/challenges/sparse-arrays/problem) today. Will be sticking with C++ for as long as I can manage!

The problem sounds simple enough. Given two lists, one of `strings` and another of `queries`, determine how many times items in `queries` occur in `strings`. The naive solution would be to iterate over `strings` in a loop over `queries` (or vice versa) while populating a result list as you went along. That would be wasteful however and, if we were to denote `s` and `q` to mean the sizes of `strings` and `queries` respectively, we would be left with an algorithm running in _O(sq)_ time.

Solving the problem with a hash map will give you a solution that can scale much better and that will run only up to _O(s)_ or _O(q)_ time.