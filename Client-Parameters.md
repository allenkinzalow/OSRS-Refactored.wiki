|Parameter | Definition | Actual Value|
|----------|-------|-------|
|    1     |   Member World   | true  |
|    2     |   -   | true  |
|    3     |[Game Type](https://github.com/kinztechcom/OSRS-Refactored/blob/master/src/GameDefinition.java)|5|
|    4     |Default|true|
|    5     |[Build Type](https://github.com/kinztechcom/OSRS-Refactored/blob/master/src/BuildType.java)|0|
|    6     |[World List URL](https://github.com/kinztechcom/OSRS-Refactored/blob/master/src/World.java#L23)|http://www.runescape.com/slr.ws?order=LPWM|
|    7     |World Type|1|
|    8     |Port Type|0|
|    9     |World ID|318|
|    10    |Hide World List|0|


# Explanation

## Member World - 1
True/False

## Game Type - 3
In the OSRS client there are currently 6 defined game definitions
* RuneScape (0)
* Stellar Dawn (1)
* Game 3 (2)
* Game 4 (2)
* Game 5 (4)
* RuneScape 2007 (5)

## Build Type - 5
In the OSRS client there are currently 4 defined build types
* LIVE (0)
* RC (1)
* WIP (2)
* BUILDLIVE (3)

## World List URL - 6
The world list is created on demand and returned as data written to a .ws file which is [loaded and read](https://github.com/kinztechcom/OSRS-Refactored/blob/master/src/World.java#L23) through
a URL session each time the world list is opened.
### Structure
* World Count - Unsigned Short
* Loop:
   * World ID - Unsigned Short
   * World Type - Int
   * World IP Address - String
   * Tooltip - String
   * Flag ID - Unsigned Byte
   * Player Count - Unsigned LE Short (I believe)

## World Type - 7
|ID|Type|
|----|----|
|0|F2p|
|1|P2p|
|4|PvP|
|32|Bounty|
|1024|High Risk|

Multiple world types are represented by the following:
Type | 4 = Pvp
Type | 1 = Members

For example,
(1024 | 4 | 1) = 1029 which is a member's high risk Pvp world.

## Port Type - 8
|Value|World|JS5|
|----|----|----|
|0|43594|443|
|1|40000 + worldID|50000 + worldID|

## World ID - 9
The pre-selected World ID.

## Hide World List
0 = false
1 = true

