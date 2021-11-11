What is the game
2d infinite runner.
Changed to flappy bird clone.
Called it Crappy Bird

how win/lose
never ending game where you try and beat a previous score to lose you die after hitting one of many objects.
This was kept the same score was time survived

controls
up key -jump
down key - crouch
right key - boost
left key - slow down.
This was changed to spacebar.

var consts and fuctions needed

 -add details to the function

var canvas

 var playerXpos

var playerYpos 

var playerXspeed 

var playerYspeed 

const PLAYER_SIZE

var username

var speed  

var difficulty 

var pass 

var score = 0;

var starting 

var gamerun

var spaceKeyPressed  
      
const SPACE // keycode

var bg

function mainloop-holds basic starting commands and initial gamestart options also deals with gameover

var obsCount 

var objects

function makeObs- for the spawn location variation for obstacles   
                                 
const OBS_WIDTH

const OBS_HEIGHT

 var obsXpos 


 var obsYpos   
     
 var obsXspeed 

var obs 

obsXpos

obsYpos

OBS_WIDTH       
              
obsXspeed

OBS_HEIGHT

function drawObs- for obstacles creation enables objects to be created

function colorRect -for filling color rects e.g player, background, obstacles

function drawImgs- for the background image input

function colortext- for text creation for the score and game over  
 
function keypressed- for player input for controls
when spacebar is pressed player model ypos increases

function keyreleased - when spacebar released player falls until reaches the ground or jump is pressed again

function playerMove-so that the player models xpos moves up

changes xpos constantly when gamerun is true

function obsMove- so that the obstacles move towards the player and off the screen constantly when gamerun is true