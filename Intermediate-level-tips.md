# Intermediate-level tips

So you've gotten to GCL3+ and you are wondering how to best prepare for the challenges that come with the next stage of the game. Look no further.

_This page can be edited by anyone with a github account. If you have something to share that falls within the scope of this topic, please do!_

## Contents

* [Minerals, and why you'll never have enough](#minerals-and-why-youll-never-have-enough)
* [Choose your rooms wisely](#choose-your-rooms-wisely)
* [Reshuffle your rooms](#reshuffle-your-rooms)
* [Optimize your terminal-network](#optimize-your-terminal-network)
* [Trading with other players](#trading-with-other-players)
* [Defending your rooms](#defending-your-rooms)

## Minerals, and why you'll never have enough 

![labs working](https://github.com/screepers/screepswiki/blob/master/gifs/s29-labs.gif) 

Up until now, your rate of progress has been mostly influenced by how quickly you can bring in energy. That will remain important, but once you have a complete assortment of minerals you'll have a new opportunity to speed up your progress: boosting your upgraders with XGH2O. This compound gives you a +100% boost to upgrading points, thereby doubling your rate of gaining RCLs and GCLs. If you've been putting off your mineral-mining and compound-production code, you'll end up at a disadvantage compared to your neighbors who started earlier.

Of course, XGH2O isn't the only useful compound, you'll be making a wide assortment for combat purposes and other optimizations. But in peace time, XGH2O will probably end up being your most used compound.

Getting enough of each mineral type and producing enough for each of your rooms will be a challenge, but one that you can meet with a few prerequisites. The most critical piece to think about early-on is how you choose your rooms.

## Choose your rooms wisely

Creating a compound of XGH2O requires one of each mineral and 2 H. By the time you have 7 rooms (one for each mineral type) it should be possible to make it if you chose your rooms wisely. You may be able to do this sooner by harvesting the minerals from SK (Source Keeper) rooms, and SK rooms will be an important part of being able to produce enough for every room. As you gain new rooms, try to keep an even amount of each type. Although you'll be using twice as much H, those sources yield twice the amount. 

![settlement diagram](https://github.com/screepers/screepswiki/blob/master/diagrams/d00-roomChoice.png)

The above image shows an example of how you might settle around a group of SK rooms to get all the minerals needed with just 3 rooms. It is a bit rare to have this kind of diversity of minerals in one area, so you'll need to work with what you have available.

## Reshuffle your rooms

![controller unclaim](https://github.com/screepers/screepswiki/blob/master/gifs/s08-unclaim.gif)

When you first started picking which rooms to claim, you probably decided based on how many sources were available in each room and surrounding rooms. This is still important, but as you'll find out, mineral choice is just as important. You might also wish to have a better access to SK rooms. You may see a preferable settlement pattern in your area of control. Don't be afraid to unclaim controllers as necessary in order to achieve that pattern. 

It might break your heart to unclaim an RCL8 controller, but don't let that stop you! A room that isn't ideally placed will just be a burden as time goes on.

Of course, shuffle rooms only as your energy income will support it. It is possible to support multiple growing rooms from just a few fully-mined SK rooms. If you see that you have a way to go before your next GCL increase and you only have one room that is pre-RCL8, that is the perfect time to do a reshuffle. The silver lining is that you'll have an increased-cap for getting those precious controller upgrade points. This is a great way to speed things along if balanced correctly.

## Optimize your terminal-network

The next big logistics challenge will be optimizing your terminal network. You've probably already started sending energy to growing rooms and minerals to make compounds. Of course, all these transfers come at a cost. The good news is that you can reduce these transfer costs significantly by following a few rules:

* **Prioritize transfers to closer rooms** - Let's say you have two sources of H. Each source should be the primary supplier for the rooms that are closest. 
* **Reduce the number transfers needed** - To make a single compound of XGH2O, you'll need 8 raw minerals which will be used for 6 intermediate compounds. The more reactions you can do in a single room, the fewer transfers you can get away with.
* **Don't send energy for power processing** - If you are processing power, it is much better to send the power to a room with surplus energy than energy to a room with surplus power.

## Trading with other players

![market](https://github.com/screepers/screepswiki/blob/master/gifs/s09-market.gif)

A great way to fill in the gaps of your mineral network is trade with other players. Almost certainly there is someone out there with something you need that also needs something you have. Prior to the release of the built-in trading market, we did this on the #trading channel in the screeps slack network. Check back after we've all had some time to get familiar with this new feature, as I'm sure it will play a central-role in player trading.

## Defending your rooms

Within a novice area, well-supplied towers are usually more than enough to keep your rooms safe. The possibility of boosted invaders will change that. Towers will continue to be important, but more important will be an active creep defense.

It is possible for a single boosted healer-creep to outheal all six towers. A well-boosted dismantler can remove 6m hitpoints (or more) from your walls over 1000 ticks. You'll need to find an additional source of damage to protect your walls. Ramparts are widely used for this purpose.

![rampart defense](https://github.com/screepers/screepswiki/blob/master/diagrams/d01-rampartDefense.png)

The above room shows one way to structure your walls so that there is a rampart within range of every possible attack position. Dealing with a creep attacking on top of one of those ramparts as well as the tower damage will take a very creative attacker. 