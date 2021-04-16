#Project Description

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

**This will be used over back propogation if time permits**

We will be implementing reinforcement learning when designing our first person shooter video game. Reinforcement learning 
is a commonly used machine learning technique. We have learned implementation with classic style games such as chess, tic-tac-toe,
and the classic 8-puzzle. Using our knowledge, we will be creating bot controllers for movement and individual contact. 

Generalization is crucial when designing a AI that will gather data and make increasingly better choices throughout combat. Stored
gameplay data is consistently gathered for gameplay decision analysis. Therefore, we can use a premade reinforcement learning library, 
compatible with the Unreal Engine, to sculpt agent behavior through a combination of a neural network and learning models. 

### Reward and Penalty Policies
Our agent, or bot, within the first person shooter game, will learn to acheive its goal in an uncertain, somewhat simple environment
(arena). This small environment will limit the agent's trial and error for coming up with a sufficient solution of damaging the player
and navigating the arena.The AI bot will be given rewards for shooting closely to the player, landing a shot, dodging the player's shots, and 
ultimately defeating the player eventually. (Can't be too easy or too challenging). The RL will produce penalties when the bot is shot,
comes to a stalemate in movement or shooting not relatively close to the player. Therefore, the bot's goal is to maximize rewards and
limit penalties. We, as the AI and game designers, will set the reward policy. These can be classified as the rules, or limits, within
the game. We may give the AI relatively small suggestions for how to find and shoot the player, but it will be up to the bot to truly 
find its path to victory. Therefore, the AI must perform tasks to maximise reward policy beginning with little knowledge and accumulating
data throughout battle.

### Key Elements

#### Agent
Train a bot to track movement and combat decisions. This agent is a program that tracks user movement and combat data, then makes 
decisions on the data accumulated.

#### Environment
Arena based game.

#### Action
Actions provide methods for the agent to interact and alter the environment, therefore transferring between states. In our instance, rewards are given by movement in arena, and landing 'shots', or causing damage, on the user. 

We will use assessment to find which actions minimize loss and increase agent benefits.

#### Rewards
The reward function describes agent behavior. Our rewards will be defined by how easily our agent will defeat a player. Using movement and combat data, the rewards will be ever-changing from user data. The rewards can then be considered continuous and differentiable. 

## Project Success Metrics
For the project to be considered a success, the AI to be successful in defeating the player

The way we will determine success of our algorithm is that for every x games the player plays, then the Algorithm won a percentage equal to:\
![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cfrac%7B60%7D%7B1%2Be%5E%7B-0.1%28x-50%29%7D%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

