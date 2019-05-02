### Day 51

Will today begin moving away from highlighting whether or not I completed a problem since [I have found it to negatively impact my progress](https://github.com/galacemiguel/100DaysOfCode#2-trusting-the-process-).

Anyway, beginning this new half century with a review on stacks and queues. Had taken them up formally in college as a sophomore, but would like to refresh and solidify my learning by taking on this new set of problems. First read about the differences between stacks and queues, then saw a sample queue implementation. The discussion then moved to the limitation of that implementation and how it could be resolved with a circular queue. The circular queue, by comparison, allows us to take advantage of each unused space in the underlying array.

The implementation was fairly easy. Figuring out how to determine if the queue was full was the only challenge because I didn't want to rely on having to maintain a counter for the length of the queue (did it instead through modulo).

The circular queue implementation is flawed as well though in the sense that we are limited to a queue of size _n_ on declaration. I remember though that we can also work around that problem with a linked-list implementation – which again, unfortunately, has its own drawbacks. 😅