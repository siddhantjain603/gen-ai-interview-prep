# Tell me about a hard technical challenge.

## What they look for
Problem solving under constraints and what you learned.

## STAR story
**Situation.** I containerised my RAG API with Docker on a laptop with limited disk.

**Task.** Get a working image without exhausting disk space.

**Action.**
- The first build ran for over an hour and then Docker Desktop failed with a disk-related error.
- I found that the locked torch dependency was the CUDA build with several GB of nvidia packages, and a recursive chown duplicated a large layer.
- I rewrote the Dockerfile: install the CPU wheel of torch, remove the nvidia and triton packages in the same build step so the layer stays small, copy files with the right owner instead of chown, and run uvicorn directly instead of through a tool that would re-sync dependencies at start.

**Result.** The new image built and ran, and both /health and /ask answered. The README states the lesson about image size.

## Spoken version (60 to 90 seconds)
My Docker build ran for over an hour and then Docker Desktop failed because the disk filled up. Investigating, I found the locked torch was the CUDA build, which brings several GB of nvidia packages, and a recursive chown copied a large layer again. I rewrote the Dockerfile to use the CPU wheel, strip the nvidia packages in the same build step, avoid the recursive chown, and start the server directly. The image then built and I checked that health and question endpoints answered. The lesson: look at dependency size and layers early, because cloud CPU deployments rarely need CUDA.

## Hinglish tips
- Symptom -> root cause -> fix -> verification. Ye chaar step.
- Technical detail thodi rakho par ek-do specific cheezein zaroor (CPU wheel, same-step cleanup).
- Result me 'maine verify kiya' bolo.

## Likely follow-ups
- How would you shrink it further?
- Why is CUDA in the lockfile?
- What about multi-stage builds?

## My own version
Write it in your own words here.

- 

---
[Previous](03-bug-you-found.md) | [Next](05-honest-measurement.md)
