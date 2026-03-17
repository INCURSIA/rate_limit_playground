# Rate Limiting: Beyond the Obvious

Rate limiting seems simple: count requests, reject when over limit. But the "obvious" implementation carries assumptions you probably haven't questioned.

This is an interactive visual essay that breaks down 5 hidden assumptions behind common rate limiting patterns:

1. **The Timer Assumption** : Token buckets don't actually need a background timer
2. **The State Assumption** : You can enforce rate limits with a single stored value
3. **The Response Assumption** : Returning 429 instantly might be helping the attacker
4. **The Boundary Assumption** : Fixed time windows have a blind spot at every boundary
5. **The Centralized Assumption** : Checking Redis on every request can become the bottleneck it was meant to prevent

Each assumption is paired with an interactive visualization so you can see the problem and the alternative for yourself.

## Why This Exists

Rate limiting is often explained through implementation examples. This explores the reasoning behind those designs and how small assumption changes can lead to very different solutions. The focus is not on patterns to memorize, but on understanding the ideas that shape them.
