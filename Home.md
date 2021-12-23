Sonic has recently become a member of Post Chi Without Borders. After several successful missions, a special mission has been assigned to Sonic. Opposite Sonic is a n*n checkered field that Sonic must cross in the shortest possible time. To do this, he has asked you, who has a satellite image, to help him determine how long it will take for him to cross the earth.The satellite imagery you have is something like the table below:

`1 10- 4+ m  7`

`2  2  4  3- 4`

`m  1- 2+ 4  5`

`1  2  3  4  5`

`5  5  m  1  5`

Depending on the terrain and the amount of friction of each house from the checkerboard, the passage of each house will take a different time. And the numbers you have in the table above are a very accurate estimate of how long it will take for Sonic to pass that house.

Sonic must pass through the checkerboard with the following rules:

* Sonic must enter the house at the top left of the table in the first move.
* Sonic must leave the house at the bottom right of the table.
* Sonic can only move one house to the right or one house down at each stage.
* There is a magic potion in the houses that have ++ at the end of the number. If Sonic passes this house, he eats that potion and passes the next house at twice the speed.

There are hidden traps in the houses at the end of the number -1. Sonic gets injured if he passes these houses and passes the next house at half speed.
In some cells of the table, the symbol mm is seen, which means that there is a mine in that house. Sonic can not pass through these houses in any way.
For example, according to the above rules and the satellite view of the desired earth, the length of the shortest path is 21.521.5. The shortest path is as follows (suppose the upper corner house is on the left [1,1] and the lower corner house is on the right [5,5]):

* [1,1] : 1
* [2,1] : 2
* [2,2] : 2
* [3,2] : 1 gains slowness
* [3,3] : 2*2 gains speed
* [4,3] : 0.5 * 3
* [4,4] : 4
* [5,4] : 1
* [5,5] : 5

Entrance
In the first line you are given a n \ leq 1000n≤1000 which indicates the dimensions of the ground.

In the next n line, n strings (separated by space) are given to indicate satellite information. (Numbers in houses are a maximum of 1000.)

Output
Print the shortest path if there is a length.

If Sonic can not cross the ground, the phrase "Impossible!" Print.
