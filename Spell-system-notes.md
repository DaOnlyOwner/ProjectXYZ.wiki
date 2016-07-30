spell system constants
-----------------------
   * __MAX_CHARGE_TIME__: time until 100% charged for _rocks_ and _shards_
   * __EXTRA_CHARGE_TIME__: extra charge time until knockout (charge indicator becomes red).
   * __SMALL_ROCK_DIST__: max distance for a small rock
   * __MEDIUM_ROCK_DIST__: max distance for a medium rock
   * __LARGE_ROCK_DIST__: max distance for a large rock
   * __ROCK_FALL_TIME__: time it takes for a rock to hit ground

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
 * charge time (0 - 100%), determines distance and impact damage.
 * small rock goes further than big rock, does less earth damage
 * time between charge and impact seems constant, about 250ms.
 * small overcharge moment, after that rock fires + knockback
 * speed seems constant