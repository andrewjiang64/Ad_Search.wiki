Welcome to the Ad_Search wiki!


1. First of all, we still need to use memcache, guava cache is only for in-memory, it can't be shared across different processes, so memcache is the way to go, but in our first iteration we can simply use hashMap to represent the memcache, later on we will switch to memcache once we figure out how to use its apis.

2. There is one thing I'm missing in our first discussion is that for each ads, we have a budget, once this ads ran out of the budget, we can't show this ads anymore even it ranks top. There is something I'm missing in the discussion, so bascially after allocating the ads, we have to deduct the ads budget with the charge amount.