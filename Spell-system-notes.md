[Daonlyowner's spell system diagram](https://files.slack.com/files-pri/T18MWH9DG-F1E6THCCU/spellsystem.png)

Spells are a subclass of [`AActor`](https://docs.unrealengine.com/latest/INT/API/Runtime/Engine/GameFramework/AActor/index.html).  See [Components and Collisions](https://docs.unrealengine.com/latest/INT/Programming/Tutorials/Components/index.html) for information about interaction with the gameworld
(particle effects, movement, collisions, etc...).

spell system constants
-----------------------
   * `FULL_CHARGE_TIME`: time until 100% charged for _rocks_ and _shards_
   * `EXTRA_CHARGE_TIME`: extra charge time until knockout (charge indicator becomes red).
   * `SMALL_ROCK_DIST`: max distance for a small rock
   * `MEDIUM_ROCK_DIST`: max distance for a medium rock
   * `LARGE_ROCK_DIST`: max distance for a large rock
   * `ROCK_FALL_TIME`: time it takes for a rock to hit ground
   * `ROCK_HEIGHT`: initial height of the rock

queue to Spell translation:
-------------------------------
_In case of ambiguity, the first applicable spell counts._

* middle click:
    + spell contains e?
        - additional elements? **ward**
        - otherwise: **dome shield**
    + spell contains d? **earthquake**
    + spell contains a? **lightning AoE**
    + spell contains q and r? **AoE (shards)**
    + otherwise: **AoE**
* right click:
    + spell contains e?
        - no additional element: **front shield**
        - spell contains d? **wall**
        - spell contains a? **lightning storm**
        - elements q and r? **ice push**
        - spell contains s or w? **mines**
        - otherwise: **elemental storm**
    + spell contains d? **rock**
    + spell contains a? **lightning**
    + spell contains q and r? **shards**
    + spell contains s or w? **beam**
    + otherwise: **spray**

Rock spell
----------
 * upto two additional elements, with additional AoE.
 * size = number of d's (small, medium, large)
 * If the `FULL_CHARGE_TIME` + `EXTRA_CHARGE_TIME` is exceeded, the player is knocked back.
 * horizontal speed is determined by distance.
 * we may need minimal charge for rock
 * movement formula's:
      - `horizontal_pos(t) = starting_pos + (charge/max_charge) * (t/ROCK_FALL_TIME) * max_rock_dist * normalized_direction_vector`
      - `vertical_pos(t) = height - (t/ROCK_FALL_TIME)^2`