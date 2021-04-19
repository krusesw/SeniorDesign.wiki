# Project Description

## Abstract

VGAI is a project aiming to bring reinforcement learning artificial intelligence to video games in order to create unique experiences on replay. Using Unreal Engine 4, we created a demonstration game titled "House in the Hill", where the player fights against an AI that has its aiming or movement tied 
to reinforcement learning algorithms. Learn the enemy patterns and adapt, before it learns yours.

## General Description of Gameplay
For our Senior Project, we created a single player game demo titled "The House in the Hill" that utilizes Artificial Intelligence to create a more immersive and challenging experience for the player. We used Unreal Engine to create this game. The game is a 3D First Person Shooter, meaning the combat system revolves around the player controlling a character from the first-person point of view. 

The combat consists of the player character and the artificial intelligence character using projectiles to fire at one another. Each time a projectile hits a character it reduces that characters health bar by a fixed amount until one of the characters has no health left, meaning the victor is the character remaining with health left. Once the AI character is defeated, a new one spawns in and the player characters health is reset. If the player character is defeated, it's game over.

The arena is set in an abandoned "spooky" mansion surrounded by an unsalable mountain range. There are walls, trees, and other obstacles the characters can use to take cover or hide to gain a tactical advantage. The characters can move in the X and Y direction but are not be able to jump, they can however move on the Z axis either up stairs or down stairs/ledges. 

## Project Motivations
Our motivation behind using artificial intelligence is that it allowed us to create an immersive and challenging experience for the player. The AI will learn the player's gameplay patterns in order to adapt to it and create a more in depth and personalized experience. To do this we used reinforcement learning AI. This means that the AI receives "rewards" based on the success of it's in game actions, and based on the level of rewards received each round determines the best actions for the future rounds.

## Reinforcement Learning (RL) Algorithms

We used reinforcement learning to control some of our AI characters actions. Reinforcement learning is a commonly used machine learning technique involving learning based on rewards. After the AI takes an action, it observes the action's effectiveness towards it's goal. If the action was effective, it gains rewards; else loses or does not gain rewards. Dependent on the reward gain of prior actions in specific scenarios, the AI will be able to choose better actions in the future. This cycle repeats itself until the AI becomes perfect at the task it is learning.

We created two RL algorithms for our project using the MindMaker plugin for UE4:

### RL Aiming and Fire

The reinforcement learning aiming and fire works as follows:

* The AI character observes the player with its sight sense, triggering the RL aiming and fire algorithm to choose an action and start training
* The RL algorithm observes the distance to the player, and the players last 5 options for dodges (moving left, moving right, or not moving).
* The RL algorithm then picks an action based on these observations and prior reward levels for actions chosen in similar observation scenarios. Actions that can be chosen are 5 different types of shot placements. (designed to be able to hit the player anywhere between his/her full movement radius)
* After firing the projectile and observing the hit/miss, the RL algorithm may gain a reward. Reward is gained in full if the AI character hits the player. Reward is gained in half if the AI character has a near miss of hitting the player. No reward is gained for missing the player.
* After 10 shots or losing the player in vision, the RL algorithm evaluates its actions chosen and improves for the next combat.


### RL Combat Movement

The reinforcement learning combat movement works as follows:

* The AI character observes the fluctuating distance comparison of the player and nearest cover point, triggering the RL movement algorithm to choose an action and begin training
* The RL algorithm makes observations of the distance to nearest cover point and distance to the player
* After making observations, the RL algorithm increases rewards based on varying distances from AI to the player
* The RL algorithm will then choose an action based on the most recent observation numbers, prior reward levels for previous actions. The possible actions include strafing (moving side-to-side), finding nearest cover point, and approaching the player
* To focus this RL algorithm on 'offensive' movement towards the player, full rewards are given when the distance between player and AI is between 1250 and 1750. Half rewards are given when the distance is between 1000 to 1250 or 1750 to 2000. No rewards are given on values outside of this range. 
* To make this RL algorithm more greedy (for a better gaming experience), the observation space is cut down to two numbers with possible values of 0 to 4. 0 to 4 is used instead of the thousands of distance possibilities. 

## Project Success Metrics
For the project to be considered a success, the AI to be successful in defeating the player

The way we will determine success of our algorithm is that for every x games the player plays, then the Algorithm won a percentage equal to:\
![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cfrac%7B60%7D%7B1%2Be%5E%7B-0.1%28x-50%29%7D%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

Results

We were actually presently surprised with our results with the AI winning, on average 52 percent of the first games played. In the end it well exceeded our predicted number of games won

