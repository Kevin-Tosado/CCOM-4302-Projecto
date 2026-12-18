# CCOM-4302-Final Project PortalAscent
Jeremy Quintana And Kevin Tosado
For our Final Project we made a game called PortalAscent. The goal is to go through 3 distinct levels with different obstacles without dying, finding a portal and shooting it to go to the next level.
# Controls
Movement is by using either WASD or the ARROW KEYS, SPACE BAR to JUMP, Left ALT to DODGE and HOLD SHIFT to SPRINT
you can also use your MOUSE to look left to right and by LEFT CLICKING you SHOOT your gun.
# Gameplay
Level 1 is pretty straight forward, you need to look around for the portal while avoiding giant rocks that deal damage to you, if you take too much damage you lose, find the portal and shoot it to proceed.
Level 2 A bit harder, There are Statues that shoot lasers at you that deal damage, you have to avoid these lasers while trying to find the Portal to Shoot, the Statues can be destroyed if damaged enough.
Level 3 Hardest Level Now theres both Boulders and Statues shooting at you at the same time, same thing, find the portal and destroy it.
If you manage to survive all the level, congratulations, YOU WIN!!!

# Extra Info Gameplay
Each Level the player has a Different Health Amount.
Level 1 Player Health 300, Boulders deal 80 damage
Level 2 Player Health 400, Towers deal 50 damage but can be destroyed in 5 shots
Level 3 Player Health 500, Boulders deal 80 damage , Towers deal 50 damage they can still be destroyed in 5 shots

# How it was Made
First we have to start with the creation of the player character, the obstacles and the code that makes it all work. 

Firstly the Player Character, For this we downloaded a premade character from the unity asset store called Toony Tiny Soldiers Demo 
https://assetstore.unity.com/packages/3d/characters/toony-tiny-soldiers-demo-180904 here we got a soldier and some animations that come with him.

<img width="476" height="376" alt="image" src="https://github.com/user-attachments/assets/16065308-8f66-4be9-b866-e6354b41f624" />

to make him work we gave him the previously created movement options created in class, as well as the sprint, jump and dodge mechanics that we used for another one of the Homework. 
We also utilized the Player Input option in unity to make it posible. Heres the code for his movement, called SoldierMovement, apart from the movement it also contains the part for the animations, Idle and Running animations
<img width="521" height="524" alt="image" src="https://github.com/user-attachments/assets/76045ad6-516a-453c-8005-d7dbee634fda" />

Then the character was very floaty, so i added a gravity multiplier that can be changed in SoldierMovement.

<img width="682" height="545" alt="image" src="https://github.com/user-attachments/assets/6a2a8fb1-cd02-4fef-9b58-52f59414b5ec" />


Next is the code for his Shooting, we used the same shooting code as in class, nothing added.
<img width="498" height="294" alt="image" src="https://github.com/user-attachments/assets/f3884f4b-ce97-4472-a65f-30a2b0ab4d54" />

Here's the one previously used for his Dodge

<img width="535" height="471" alt="image" src="https://github.com/user-attachments/assets/a9eda94a-0dd0-4331-86ce-84d8915120f2" />

And here's the one used for his jumping

<img width="563" height="475" alt="image" src="https://github.com/user-attachments/assets/05e3af03-0b34-498a-a148-0ddc5a05f8de" />

After doing all that we made sure that all these options were added to the Player Input.

For the animations we added a Parameter in the Animator Tab for the idle animation and the  added the running animation and gave them a transition

<img width="929" height="437" alt="image" src="https://github.com/user-attachments/assets/7065392d-36d1-4025-9c4b-710be97c6ae3" />

When your speed is above 0.1 you start running, while its below 0.1 you go back to your idle animation.

We also gave the soldier a Life Value, if it reaches 0 you die and lose the game, we also gave the player a capsule collider so he can take the damage and have a collision box.

As well as Using the GameMode code we Learned in class which checks the state of you health and sees if you died so it sends you to the Game Over Scene.

<img width="556" height="481" alt="image" src="https://github.com/user-attachments/assets/ade8d933-37fc-4cdc-9bde-a1cfec2c3a18" />


After the Player, we have the totem statue. We also got this from a premade asset in the unity asset store called Wooden Totem
https://assetstore.unity.com/packages/3d/props/exterior/wooden-totem-7825 here we got the totem and its assets.
<img width="442" height="376" alt="image" src="https://github.com/user-attachments/assets/8dd8780c-3eaa-422e-bfb0-e80e42949012" />

In the game this totem shoots lasers at the player dealing damage to them if they hit, they can also be destroyed if damaged enough. For this one we gave it the same enemy and life scripts as teh ones used in class as well as giving it  2 colliders one horizontal and 1 vertical. 
We also gave it a GameObject near the eyes which is where it will be shooting from, as well as giving it AI with a Shooter Script And a sight script so it can see you and shoot at you .
Here's the Script for Sight
<img width="662" height="643" alt="image" src="https://github.com/user-attachments/assets/9fc7656d-4bb6-4949-af1d-7611b06cd980" />

Similar to the one done in class, it takes a set distance, with a certain angle range to see the player detect it and then start shooting
And next Here's the Tower Shooter Script 

<img width="626" height="672" alt="image" src="https://github.com/user-attachments/assets/93ca9e7b-fa2c-4f81-8c5d-4e61f97f6e5e" />
<img width="664" height="648" alt="image" src="https://github.com/user-attachments/assets/a8431174-78c4-47ad-bedc-c7e7ce156b79" />

It utilizes the AI Sight for its Tower Sight for its Sensor, fires from the GameObject with the enemy bullet prefab we used in Class but a little bit modified. 
Here's the enemy "bullet", its really a laser that shoots straight to the player when in vision

<img width="445" height="359" alt="image" src="https://github.com/user-attachments/assets/a52a5717-a3d1-4e91-94e2-40b5d09eeffc" />

It still utilizes the Auto Destroy de Contact Damager Scripts done in class but not the forward movement since that was moved to the Tower Shooting script because the bullet would shoot but it would be side ways, this solved the problem and made it be directed at the player as a laser.

We also got the Player Bullet Prefab that is basically unchanged from the one used in class

<img width="333" height="326" alt="image" src="https://github.com/user-attachments/assets/98704978-4906-454a-a00d-b5c13fd0120f" />

It has all the same Scripts as Before, Forward Movement, Auto Destroy and Contact Damager
And Finally we got the Rock Prefab 

<img width="488" height="355" alt="image" src="https://github.com/user-attachments/assets/5020b958-9644-4b84-8f30-6fb5b6757225" />

All this one has is the collider for when it hits the player with the same Auto Destroy and Contact Damager Scripts as the bullets but i has 2 capsule collider one for when it touches the floor and one for when it touches the player. There needed to be 2 because if not either it would fall through the floor or the player would take no damage from it.

We also used a new ContactFloor Similar to damager so the Rock wouldn't break when touching the ground 

<img width="463" height="284" alt="image" src="https://github.com/user-attachments/assets/630f789b-a6e2-4425-a97b-85b4cf5899b1" />


We also used the WaveSpawner code we learned in class to spawn the rocks in certain intervals

<img width="550" height="514" alt="image" src="https://github.com/user-attachments/assets/1a96bce6-a6a3-4bbc-91ba-020f5b14f67d" />


The last thing would be the Portal, all we gave it was a box collider and the Script for Life and one for the scene transition called PortalTransition.

Here's the Portal and the Transition Code, there's one on each Level.

<img width="404" height="361" alt="image" src="https://github.com/user-attachments/assets/8479a140-a257-46c3-ae02-5e6da9b8e8eb" />


<img width="410" height="231" alt="image" src="https://github.com/user-attachments/assets/5d61d2fd-c3d1-45d3-9914-ee912830cf6f" />

This last one shows the Life script for the portal, you drag the object and then put PortalTransition.DestroyPortal, so when it dies it sends you to the next level

<img width="354" height="273" alt="image" src="https://github.com/user-attachments/assets/4773b84d-e108-4f8f-a71d-f326b49d4a86" />



# Levels

For this project we build five diferent scenes to with different obstacles. For the first scene we made a rocky mountain that has boulder falling down: <img width="1143" height="477" alt="Screenshot 2026-12-18 003646" src="https://github.com/user-attachments/assets/45bd2787-8875-45ec-9ebf-57eea3133480" />


 For the second scene we made a desert with status trying to kill you: <img width="1153" height="475" alt="Screenshot 2026-12-18 003817" src="https://github.com/user-attachments/assets/92fb3c56-da1d-4429-830a-f29ad432bd20" />



For the third scene we have a mountainous green place that has both boulder and statues there to stop you from reaching the finish line: <img width="1147" height="431" alt="Screenshot 2026-12-18 003832" src="https://github.com/user-attachments/assets/25f3af57-6374-4d6d-b3e4-43d35f7f7ea8" />

After Finishing each scene me made walls around the edges so the players doesn't just fall off randomly.

For the last two scene we have the winners and losers outcome: <img width="1171" height="475" alt="Screenshot 2026-12-18 003912" src="https://github.com/user-attachments/assets/bba41328-bfa5-4d81-baca-edfbb4a0217e" />

If you destroy all portals you get the You Win Scene 

<img width="1158" height="477" alt="Screenshot 2026-12-18 003856" src="https://github.com/user-attachments/assets/e83e8fdb-582b-4018-a45d-af792393fd6b" />

If you lose all your life you get the Game Over Scene

# Now for the Final results for each Level Scene
# Level 1
This level only has the boulders that spawn to attack you. 
Level 1 Player Health 300, Boulders deal 80 damage.

<img width="723" height="401" alt="image" src="https://github.com/user-attachments/assets/22e3e023-0fa3-4e53-8c93-c5616094ff24" />

# Level 2
This Level only has the Totem Statues Attacking you.
Level 2 Player Health 400, Towers deal 50 damage but can be destroyed in 5 shots.

<img width="737" height="401" alt="image" src="https://github.com/user-attachments/assets/12790ffb-cadc-47a2-8c4c-e971ef485ec1" />

# Level 3
This level has both Boulders and Totems around.
Level 3 Player Health 500, Boulders deal 80 damage , Towers deal 50 damage they can still be destroyed in 5 shots.

<img width="743" height="419" alt="image" src="https://github.com/user-attachments/assets/90d545ca-3a4e-4f78-b06b-f4c314276e1e" />

 
