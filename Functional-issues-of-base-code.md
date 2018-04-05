### List of Functional issues

### What works the way it should.
1. The game successfully displays an incremental number of shots and a decremented remaining ships.

2. It gives correct messages with respect to player's move to indicate success or failure.

3. At the end of the game, the pop up screen shows a message which shows that the game has been won and in how many shots.


### What does not work the way it should

1. After clicking OK on the popup screen after winning the game, no option to try again from the game screen itself, need to close it completely and get back to it.
   ## STATUS: Fix

2. When player hits a cell that has already been hit, the number of shots still increases.
   ## STATUS: Fix

3. Also, the game does not end on its own after winning the game, the user can still hit on the cells while the number of shots increases and remaining ship shows 0(need to close the screen from the close button for the game to end).
   ## STATUS: Fix

4. Previous score is not recorded, so player cannot beat and know the high score.

5. No data stored about player such as Player Name.

6. The ships are always placed in same position, every time the user plays the games, all the ships remain in their same 
   spots.
    ## STATUS: Fix

## List of resources not being used

### In the battleship.css file there are two part of code that are not being used
### Example

#shotCounter {

}

#box00{

}

### Besides that,there are also description in the battleship.js that are not being used
### Example

// var response = prompt('Do you want to play battleship? Yes/No');

// if (response.toLowerCase() === 'yes') {
    alert('Awesome! Let us begin!');
 } else {alert('Doh!  Maybe next time :( '); }