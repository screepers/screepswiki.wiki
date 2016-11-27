NOTE: This page is incomplete, and is a work in progress.

Just starting out? Check out these tips for newcomers. This will introduce you to the basics of slack, reference links, and community driven code that can enhance your screeps experience.

_This page can be edited by anyone with a github account. If you have something to share that falls within the scope of this topic, please do!_

## Contents

* [1. Slack basics](#1-slack-basics)
  * [1.1 Channels, where to find help, and where to find information](#11-channels-where-to-find-help-and-where-to-find-information)
  * [1.2 Posting code](#12-posting-code)
* [2. Important reference links](#2-important-reference-links)
  * [2.1 Official Screeps API documentation](#21-official-screeps-api-documentation)
  * [2.2 Lodash documentation](#22-lodash-documentation)
* [3. Community driven and developer code](#3-community-driven-and-developer-code)
  * [3.1 LoAN and alliances](#loan-and-alliances)
  * [3.2 screepers](#screepers)
  * [3.3 Screeps Private Server](#screeps-private-server)

## 1. Slack basics 

The official slack for the game, https://screeps.slack.com/, is the central hub of the Screeps community. As of now, there are 80 public channels, and countless private channels. 

## 1.1 Channels, where to find help, and where to find information

Help can generally be found in [#help](https://screeps.slack.com/messages/help/), but you may need to go to a more specific room to get the help you need, like [#typescript](https://screeps.slack.com/messages/typecript/), [#python](https://screeps.slack.com/messages/python/) or [#screeps-cljs](https://screeps.slack.com/messages/screeps-cljs/) for language specific issues, or [#operatingsystems](https://screeps.slack.com/messages/operatingsystems/), [#behaviortrees](https://screeps.slack.com/messages/behaviortrees/) or [#statemachines](https://screeps.slack.com/messages/statemachines/) for various styles of code bases.

Out of the channels available, [#general](https://screeps.slack.com/messages/general/) is the common area where players can talk about screeps related topics. Share a current battle, how you implemented something, or just comment on whats going on in the world.

[#announcements](https://screeps.slack.com/messages/announcements/) will assist in your keeping track of important things in the world. Whenever there is an expansion, it is customary for someone to notify others about it, referencing the sector name (e.g. E55N75). tweets from @ScreepsGame are also acceptable to share if no one has shared that particular tweet already. Please do not hold conversations about any posts in this room, but reactions are welcome.

If you have a particularly nifty piece of code you'd like to share, post it in [#share-thy-code](https://screeps.slack.com/messages/share-thy-code/), or just swing by to see what others have posted. Most pieces of code are pinned, so you may have to click the pin icon to see them.

[#thewarpath](https://screeps.slack.com/messages/thewarpath/) has a community driven slack-bot that lets you know about any military action around the world. It can provide you entertainment, or inspiration for your own offensive or defensive code writing.

[#random](https://screeps.slack.com/messages/random/) can provide you with an outlet for off-topic things. Other games, odd YouTube videos, funny pictures are common things to see or post in there.

## 1.2 Posting code
When you want to share a piece of code, be it for asking for help, sharing with others, or referring to a specific variable or function name, there are three ways of doing it.

First, there is the inline option. Place a single back tick before and after the text you want to share. (picture needed)

The second option is a multi-line option. Place three back ticks before and after the text you want to share. This is typically used to show console output, or a few lines of code (picture needed)

The third way, which is best for longer pieces of code, is the snippet. Click on the plus sign to the left of where you type, and select snippet. In the popup it gives you, ensure you use the language drop down on top to select the appropriate language so it highlights properly. ![snippet](http://i.imgur.com/X0OoV80.png)

## 2. Important reference links

Below are a few reference links that will serve you well, whether you're a beginner or an experienced veteran of the game.

## 2.1 Official Screeps API documentation

The [API Reference](http://support.screeps.com/hc/en-us/articles/203084991-API-Reference) is the official documentation of the game's API. You will find an inheritance tree on the main page, as well as all of the available constants starting around halfway down the page. Individual classes are defined on the pages listed on the right. A slack-bot response will give you the link to it, if you type `!docs` in one of your messages.

If you are looking for how to do something, try to ask yourself, "If I made the game, where would I put this feature?" For instance, since pathfinding requires locations to function, the first place I would look for pathfinding API calls would be the `RoomPosition` page. There, you would find the `findPathTo` function, which also links to `Room.findPath`, which will also link you to the `PathFinder` object.

## 2.2 Lodash documentation