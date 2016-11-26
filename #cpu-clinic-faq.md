# Welcome to the CPU Clinic
_Please `FIND_SEAT` and wait for your name to be called_

## Contents
* [Placebos](#placebos) - Things that might may seem to be an optimization (but generally aren’t)
* [Common ailments](#common-ailments) - Common sources of CPU issues
* [Self-diagnosis](#self-diagnosis) - Questions to ask yourself before a group-diagnosis
* [How to ask for help](#how-to-ask-for-help-group-diagnosis) - Key steps to take to improve quality of feedback you receive in channel.

## Placebos
* Caching data retrieved by a `Room.find()` call is an unnecessary task as the function’s base code already performs this optimization on your behalf. Filters will not be cached, but the basic data provided pre-filtration will be cached.
* Optimizing big chunks of code that you have no profiling data for - first profile, then optimize.
* Before writing your own movement/path-caching function, try implementing your optimizations using optional parameters for `Creep.moveTo()`. When you write your own function, it can serve as a comparison benchmark. In many cases it will be difficult to improve upon the efficiency of `Creep.moveTo()`.

## Common ailments
* Excessive amounts of objects in `Memory`.  (e.g. storing dozens of `RoomPosition` objects can be very slow to parse.  Try a different more JSON-friendly data type) ((Such as?))
* Excessive numbers of creeps (e.g. spawning 3 small creeps to do the same work as one large creep)
* Filtering large collections (e.g., `Game.creeps`, room structures, etc.) unnecessarily
* Repeated filtered finds in same tick (e.g. filtering `FIND_STRUCTURES` several times for different things)
* Repeating finds every tick for pathfinding needs (e.g. when you find a list of nearby points of interest to travel to and feed them to `PathFinder`).
 * This may be necessary for special purpose code like your attack code.
 * However outside of pure military attack it’s best to use this very sparingly.
* Code and creep behavior related to recovering dropped resources. 
 * If possible, see if you can reduce dropped resources, perhaps by reducing the number of cases where a creep will time out while carrying something, or by avoiding overflow from harvesting.
 * Whatever is left over after reducing these cases may not be very cpu-efficient to retrieve. One notable exception are the dropped resources from SK rooms. They occur at a consistent rate and are high enough in quantity to justify retrieval.
* Remote harvesting with long distances to drop-off point (i.e., more creeps needed for the same amount of energy, see: excessive numbers of creeps)
* When using `RoomPosition.findInRange()`, any filter you include will be applied to all possible elements before limiting by range. Consider using it without a filter and filtering the results.
* Unnecessary calls to `Creep.transfer()` each tick while a creep is filling its storage from a slowly replenishing source. Wait until that source has a maximum amount of available resource that makes sense to transfer and call it once on that tick.

## Self-diagnosis
* How often am I checking what needs to be spawned? Am I checking it even when there are no spawners available?
* Do I call find on the same type of item several times with a slightly different filter function? Could I do the same work in a single find call?
* Do I do a find for dropped energy in every tick and feed it to path finder? Could I do the find once, pick a target, and skip doing the find until `PathFinder` arrives at my target destination or my creep gives up navigating there?

## How to ask for help (group diagnosis)
* Tip: Use the profiler found here: https://github.com/gdborton/screeps-profiler
* Your average CPU used per tick
* Your CPU used according to each role per tick 
* Your role count
* Output from Game.profiler.print(25) if using screeps-profiler
* Only share as much code as you feel comfortable sharing, we might be able to find potential leads just through asking questions

```javascript
require( 'AuxRoom' );
require( '_SysSettings' );

var dd    = require( '_SysMemory' );
var ControllerCreep = require( 'ControllerCreep' );
module.exports.loop = function () {
    var pSysMemory = new dd();
    var pControllerCreep = new ControllerCreep();
    pSysMemory._unloadMemory();
};
```