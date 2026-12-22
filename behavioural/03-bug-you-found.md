# Tell me about a bug you found and fixed.

## What they look for
Ownership, debugging method, honesty about impact and prevention.

## STAR story
**Situation.** In the semantic cache backend, an in-memory fallback is used when Redis is not available.

**Task.** While writing project notes I read the code again and wanted to be sure the fallback path was correct.

**Action.**
- I noticed the fallback returned a field named distance while the chat service read vector_distance, so a cache hit through the API without Redis would raise a KeyError.
- I fixed the field name and added a regression test that exercises the fallback path.
- I also moved the nearest-match code into one shared module used by both the live app and the backend, so the two copies cannot drift apart.

**Result.** The live Streamlit app used the other code path, so users were not affected. The test suite grew from 41 to 47 tests.

## Spoken version (60 to 90 seconds)
While writing notes I reread my cache backend and found that the in-memory fallback returned `distance` while the chat service read `vector_distance`. Without Redis, any cache hit through the API would have raised a KeyError. The tests only covered the Redis path, which is why it was missed. I fixed it, added a regression test, and then removed the underlying risk by moving the matching logic into one shared module. The live app was not affected because it used a different code path, which I make a point of saying clearly.

## Hinglish tips
- Impact ko inflate mat karo. Live app affect nahi tha, ye saaf bolo.
- Prevention: test + ek shared module.
- Seekh: fallback paths ke tests chahiye.

## Likely follow-ups
- How did you find it?
- Why did tests miss it?
- How do you avoid duplicated logic?

## My own version
Write it in your own words here.

- 

---
[Previous](02-decision-with-data.md) | [Next](04-technical-challenge.md)
