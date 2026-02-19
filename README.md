# Remember
## Computer Vision system that keeps track of the last recorded sightings of various items

This requires a model that takes an image as the input and returns a list of items of
arbitrary length, and each of the items is encoded as an embedding. This embedding
should convey information like "blue shirt", and "Aanand wearing a blue shirt", and
"pen", etc. so that we can store these embeddings' last sightings in a database and
use another model to query those embeddings for search.

I want to be able to perform searches like "show me the last time that I wore my blue shirt",
or  "show me the last time that Aditya came to visit me". Post-embedding, the system should
also develop an intuition about more important things. When someone shows up on camera
several times, they would probably be considered my friend, or lover if we're kissing.

### Evaluation

We can evaluate this system as follows:

- Given an unseen video, how many of the questions can it answer correctly?
- An "answer" would be a frame within the source video;
  an LLM can be tacked onto this frame and its metadata to generate a human readable answer if necessary
