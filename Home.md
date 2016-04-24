# Robot Plays Minesweeper
Just like you, this robot watches through screens and clicks by mouse. But, it is fast.
[[https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/preview.png]]
* Download Executable: [MinesweeperRobot.exe](https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/MinesweeperRobot.exe)

## Getting Started
1. Double click "[MinesweeperRobot.exe](https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/MinesweeperRobot.exe)"
2. Done.
3. Watch it on fire.

## Strategies
There are 3 strategies: random, count, brute-force.

### Random Strategy
* Randomly select grid.
* Lowest computation cost.
* Used when other two strategies producing no results.
* Used at the start of game.

### Count Strategy
* Count surrounding 8 grids of each number grid.
* eg. [[https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/preview-count.png]]
* Relatively low cost.
* Can produce 100% confident results.

### Brute-Force Strategy
* Most reliable strategy.
* Iterates through all possibilities along side.
* eg. [[https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/preview-bruteforce.png]]
* Huge cost; therefore, computation size is limited.
* Can produce exact results.
* Used in later stage of game.

## Download
* One Single Executable: [MinesweeperRobot.exe](https://raw.githubusercontent.com/tommyinb/MinesweeperRobot/master/MinesweeperRobot/bin/MinesweeperRobot.exe)
* Size: 183KB
* Framework: .NET 4.6
* Release Date: 2016/04/24

## External Links
XP Minesweeper: [http://www.minesweeper.info/downloads/WinmineXP.html](http://www.minesweeper.info/downloads/WinmineXP.html)