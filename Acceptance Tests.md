# Use case acceptance tests

### UC.1

GIVEN: The players have decided to start the game
WHEN: There are still players who haven't drawn, the next player in a clockwise circle draws a tile. This continues until all players have drawn a tile
THEN: If no two or more players have a value that is the same distance from 1A, the player with the tile drawn closest to 1A is chosen to go first

GIVEN: The players have decided to start the game
WHEN: There are still players who haven't drawn, the next player in a clockwise circle draws a tile. This continues until all players have drawn a tile
THEN: If two or more players have the a tile the same distance away from 1A this process is repeated from step 1 until only one player has a tile closest to 1A

### UC.2

GIVEN: The game has started an no player has been given a hand yet
WHEN: Until all players have a full hand; starting with the player who will go first and going clockwise all players are given six random tiles from the tile pool
THEN: The first turn of the game starts with the preselected “first player”

### UC.3

GIVEN: Player ends turn
WHEN: There are available tiles to be drawn and the player has a full hand with no unplayable tiles
THEN: The player’s turn ends drawing no tiles

GIVEN: Player ends turn
WHEN: The player has no unplayable tiles and has played a tile this turn
THEN: The player draws a new tile

GIVEN: Player ends turn
WHEN: The player has x unplayable tiles, has played a tile this turn, and there are enough tiles to draw
THEN: The player then draws a new tile, discards all unplayable tiles, and draws

GIVEN: Player ends turn
WHEN: The player acts to draw a tile and there are no more tiles in the pile to draw
THEN: No more tiles can be drawn and the players turn ends

### UC.4

GIVEN: The player places a founding tile (any tile which connects 3 or more tiles that are unassigned to a corporation)
WHEN: There is an available corporation to be founded
THEN: The player chooses the corporation and if stock is available for the founded corporation the player receives the founder’s stock 

### UC.5

GIVEN: Player places a merging tile
WHEN: The tile is placed adjacent to only one existing corporation
THEN: The tile joins the area of the existing corporation

GIVEN: Player places a merging tile
WHEN: The tile is placed adjacent to two or more tiles assigned to different corporations of unequal size
THEN: The larger company absorbs all smaller corporations and a merger use case is started

GIVEN: Player places a merging tile
WHEN: The tile is placed adjacent to two or more tiles assigned to corporations of equal size and any number of smaller sized corporations
THEN: The player decides which of the corporations of the same size will absorb the others and a merger use case is started

### UC.6

GIVEN: Player plays a tile that does nothing
WHEN: The tiles placement does not result in a group of 3 or more connected tiles
THEN: The system records the placement of the tile

### UC.7

GIVEN: Player decides to hold  after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides the amount of stocks for which defunct corporation(s) to hold
THEN: The stocks are held by the player and recorded in the system

GIVEN: Player decides to hold  after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides to hold an amount of stock(s) from one or more of the now defunct corporations which is greater than the number of stocks they hold for that corporation
THEN: The system holds the maximum number of stocks that the player holds for the specific corporation in which they have overstated for

### UC.8

GIVEN: Player decides to sell after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides to sell x number of stocks from corporation A that is now defunct
THEN: The system handles the sale by removing the stocks from the player and gives them money equal to the current value of stocks for corporation A * x (number of stocks from corporation A sold)

GIVEN: Player decides to sell after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides to sell more stocks for a now defunct corporation that they own
THEN: The system only allows the sale for the number of shares that the player has of that company and returns number of share(s) sold * current price for each share

### UC.9

GIVEN: Player decides to trade after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides to trade an even number of stocks from one defunct corporation from the merger
THEN: The system gives the player an number of shares equal to half the number of shares traded in

GIVEN: Player decides to trade after a merger and the player has stock(s) of one or more of the corporation(s) that have become defunct after the merger
WHEN: The player decides to trade an odd number of stocks from one defunct corporation from the merger
THEN: The system gives the player a number of shares equal to half of the sum from the number of traded in stock minus one of the surviving company

### UC.10

GIVEN: Player decides to buy
WHEN: The player decides to buy 1-3 stock(s) and has enough money to purchase the stock
THEN: The system removes the price per share * number of shares bought and gives the player the number of shares bought (1-3)

GIVEN: Player decides to buy
WHEN: The player decides to buy 1-3 stock(s) in a corporation but doesn't have enough money to buy the stock
THEN: The maximum amount of stocks purchasable with the available money of the player has are sold, if no stocks are purchasable then nothing happens.

GIVEN: Player decides to buy
WHEN; The player decides to buy stocks for multiple corporations where the total number of stocks purchased does not exceed 3 and the player has enough money to purchase each stock
THEN: The system process the transaction, removes the money from the player and assigns the player the purchased stocks

GIVEN: Player decides to buy
WHEN: The player decides to buy stocks for multiple corporations where the total number of stocks purchased does not exceed 3 and the player does not have enough money to purchase the stocks
THEN: The system prevents the transaction and notifies the player

### UC.11

GIVEN: Player decides to end the game
WHEN: The win conditions are satisfied
THEN: The system totals the values of each player and the winner is decided and the game is ended

GIVEN: Player decides to end the game
WHEN: The win conditions are not satisfied
THEN: The system does not allow the game to end
