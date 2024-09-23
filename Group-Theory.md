* Loosely speaking, a **group **is a **set of actions** satisfying some mild properties:
  * **deterministic**
  * **reversibility**
  * **closure **(if you do a sequence of moves that is still a move)
* A **generating set** for a group is a sub-collection of actions that together can produce all actions in the group - like a spanning set in a vector space.
* Given a generating set, the individual actions are called **generators**.

The set of all possible ways to scramble a Rubik's cube is an example of a group. Two actions are the same if they have the same "net effect", e.g., twisting a face 1 time vs. twisting a face 5 times. Note that the group is the set of actions one can perform, not the set of configurations of the cube. However, there is a bijection between these two sets (if you take any scrambled configuration and a fixed solved state there is one way to go from one to the other).

The Rubik's cube group has $4.3*10^9$ *actions* but we can find a generating set of size 6.