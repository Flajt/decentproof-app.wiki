## Where is everything hosted?

Currently, the project is running with the help of two services.
1. [Scaleway](https://scaleway.com), an EU based cloud service provider, where we run the functions.
2. [Deta](https://deta.sh), an Berlin based start, where we use the DB and File storage options, to deal with keys (signing, firebase & API)
<br>

## Why not run everything on Deta?

That was the orignal idea, however it seems to be currently impossible as the backend crashes if you want to sign things with a 502 error and no logs.

<br>
## Why cloud functions?

It seems to be cheaper than using something dedicated, also I wasn't able to figure out container pricing on scaleway (what I'm build for).<br>
As I didn't work with cloud functions before, I thought this might be a viable use case? (Correct me if I'm wrong)<br>
BUT, if, for some reason, this project gets traction, I would migrate to something container based.<br>
