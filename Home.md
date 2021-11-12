Welcome to the Glide.io wiki!

What is the game: GLide.io, the point of this game is to glide thorugh the pillars eachtime you do so you gain 2 points to your name.
Controls: movement: your character will fly with his jetpack by holding down spacebar 

the veribles used: 
 var playerXpos = 50;
        var playerYpos = 50;
        var playerXspeed = 5;
        var playerYspeed = 4;
        const PlAYER_SIZE = 20;
        var yVel = 0;

        const SPACE = 32;
        var spacePressed = false;
        var cPressed = false;

        var pipeXpos = 300;
        var pipeYpos = 279;
        var pipeXspeed = 5;
        var pipeYspeed = 4;
        const PIPE_SIZE = 600;
        const PIPE_WIDTH = 20;
        const PIPE_HEIGHT = 800;
        var yVel = 0;
        const ENEMY_SIZE = 0;

        var start = true;
        var gamerun = true;
        var score = 0;
        var reset = true;

























-Vars: var playerXpos = 0;
      var playerYpos = 0;
      var playerXspeed = 5;
      var playerYspeed = 4;
      const PlAYER_SIZE = 20;
      var yVel = 0;
-what cars: vars contain the movement/functions needed for jtepack joyride
Function: Spaceba = Fly
eg var playerXpos=num

Planning:  

List of variables you will need (copy paste from your code but simplify = no numbers written in) 

Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

gameRun = true // this is for running game and game over 

Array  

Enemies (old muliple objects for enemy info) 

 
Object  

enemy 

Enemy variables 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 


Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 
Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 
playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 
makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 


drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 



colorRect 

// draws rectangle gets x,y,w,h, color  

 

 