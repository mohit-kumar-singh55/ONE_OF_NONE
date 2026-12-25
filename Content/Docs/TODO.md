# *Deadline is 11月05日*



* *first make the hosting/joining system with the local listen server*
* *then add EOS, if network access getting restricted due to firewall*



* *use Unreal Engine's "Chooser" plugin to create directional hit reactions (https://www.youtube.com/watch?v=d6icw1-KPwI)*
* *body parts dismantling (https://www.youtube.com/watch?v=A4LkOIYMXhQ)*
* *seamless gameplay to cinematic action blending (https://www.youtube.com/watch?v=buVZ7-0NX94)*
* *use ragdoll when got hit (or physical animation https://www.youtube.com/watch?v=46NfgXlnCzM)*
* *in ai npcs and player characters, add the functionality that if somebody comes in their trigger area, they will rotate their faces and look at them slowly*
* *can create animation without mocap using free plugin (https://www.youtube.com/watch?v=mkzj4lvXgBM)*
* *if possible, make the system that after the fight, the player can pickup the body parts (torn off from them during fight) and put them back on their place with some animation like (https://www.youtube.com/watch?v=-QZsOFUHLq8), this can act as healing*
* with this flare gun "https://www.fab.com/listings/26589af1-f7ea-497f-8142-02ae2924d4c1" player can light up dark places. the final output lightning should look like the ending scene of Jurassic world rebirth
* Add motion matching (also for the correct hit reaction \& transitioning smoothly from ragdoll to animation)

  * https://www.youtube.com/watch?v=UlNqYWuXcTw\&list=PLzdmunzFk\_kYAicjgFfYDRdr755C6eRsP\&index=1
  * https://www.youtube.com/watch?v=zfEZo1oz\_xI
  * https://www.youtube.com/watch?v=-r4nafTJI5c\&list=PLSCf9vYpqk3O3H-vOqPDVJDUZM4k0zSFz\&index=1
  * add ***Multicharacter Motion Matching***

    * https://youtu.be/UP3zWCMPn3E?si=EhoQ8VfCodyTEF\_p\&t=217

      * to use it just migrate the sample to our project

        * or understand it:

          * https://www.youtube.com/watch?v=3\_gsPYqBB84



* *action controls: Controller*
* *input combinations for attack and also input for blocking an attack*
* *2 kinds of cameras, normal \& target lock*
* *all of the animations required (including martial art attacks, weapon, etc)*
* <i>~~when created npc, add the icharacter interface to it, otherwise it will not come up in the contextual interaction search~~</i>
* combo input (player intended attack not performed by the dynamic attack selector)



### *TODO:*

* add the handle defeat logic
* make one let hopping animations and assign them in the Walk State in ABP\_Tommy\_Combat
* ~~fix the trace start, end, radius for each attack~~
* in the FindBestContextualTarget function, remove the filter that the target should be Idle, its not necessary, otherwise nobody will be able to attack or contextual counter
* ~~during the ANS\_AttactWindow, instead of sending bone name in the Trace Socket Name, send actual socket names after creating respective sockets in the skeletal mesh~~
* ~~currently camera shake is implemented the wrong way, its shaking the attacker as well. fix it.~~
* current spectating implementation is a work around. implement it later using Spectator pawn.
* ~~stop movement and rotation while attacking~~
* change actors hit this window to body parts hit this window, allowing to hit same character multiple time in the same attack window it the hitting body parts are different
* add dodging, etc (https://www.youtube.com/watch?v=VfYw1BFONx0\&list=LL\&index=11\&pp=iAQBsAgC)
* **add hands and feet IK in most of the attacks** (when the IK target is in range), so attacks just don't feel hitting the air
* currenlty in tick of bp\_tommy: Manually Rotating Camera with the root motion during Contextual Attack. Note: Later add one more check for "Contextual Cinematic Camera is not active" once we have cinematics for each contextual attack otherwise cinematics camera might not work properly
* ~~after the character dies, setting its capsule collider to no collision but its working onlyfor server, instead use a repnotify on death and disable the collisions there.~~



~~add a anim notif on the animations at the end, so from that point we can cache the input for the next attack~~

~~add leave session ui, so match can be restarted~~

~~add waiting lobby before proceeding to the main stage~~

~~shorten attacker's anim length~~

~~add target lock~~

add more attacks

~~add contextual cinematic camera to the attacks \& slowmotion as well if possible~~

physical animation

~~muzzle spark effect~~

blood effects (blood effect like in this video: https://youtu.be/8RQt23aY45M?si=SRDR2umcqB3LTdnI\&t=91)

paint some blood textures on the body parts

kick out (call leave session for) all the client first before the server leaves the session (by clicking the leave session button)

~~fix "not allowed to attack" bug~~ : Fixed it by not allowing contextual attacks with cached input

convert title menu ui and settings ui into diegetic ui

add hand grenade as throwable weapon

~~the hit ripple effect currenlty billboarding camera. make it to face the hit normal~~

"Take Recorder" or "DemoNetDriver" : one is used to capture gameplay as animations and other is used as a replay system (like replaying the death sequence, etc) in ue (or use this for the creation of PV/Trailer)



~~target lock~~

~~target lock not working for client~~

make the target lock talk with the contextual target lock

~~break target lock when aiming or when tried to rotate camera violently~~

combat idle animation during target lock

~~physical animation (or try manually interpolating ragdoll)~~

~~don't play contextual cinematics for npc (use IsNPC function from ICharacter)~~

different level sequence for different contextual attack \& separate for attacker \& victim

add sfx, camera shake, etc in each level sequence

~~fix the チンコ視点 bug coming from the contextual camera sequence~~

~~shooting is allowed only when aiming~~

create a proper audio system including replication (i don't think multicast is a good way), audio mixer, background loading, etc)

add the 回避、perry

fix the bug that even when one leg is taken off with gun, the player dies (which should not happen)

(in order to take off body parts from the dead body on client side as well, check for collision with dead body on client side and then sever it off)

add effects and also change the current pistol muzzle effect (because that's a hit effect)

disable the controls, etc when match phase turs to Finished

add a little delay before going to result level

add fade in and fade out when changing levels

add transition level

implement EOS (also for player name)



in hit reaction:

* ~~apply actual impulse~~
* ~~lerp back to animated state using set all bodies below physics blend weight~~
* resolve the trycheckcollision function for performance \& readability
* ~~fix errors, check the screenshot from the notifications~~
* ~~fix the impulse being too much sometimes (may be because of the extra chest impulse)~~
* ~~and add some knockback, no matter where it got hit~~
* getting up animation for the victim after the contextual attack



~~make the shopkeeper aim the players head whenever it enters the trigger~~

shopkeeper fires back the headshot when got attacked but the player



shopkeeper uses its left hand to take item from counter or put them on counter, ~~so that's why put the shopkeeper on the left side of the shop~~

~~place a mini computer screen kind of monitor on the right side of counter~~ and show the price of the current purchase (like if sold something, show +250, if bought something, show -250)

add blood dripping from the body parts hanging in the shop



~~interactable high light is showing only on the server side, fix it with multicast~~

~~instead of interactable high light, use the Fresnel material and for the item showcase in shop, use the static mesh body parts~~

~~make the weapon base class the parent class of detached body part, to use them as weapon as well~~

~~detached body parts after buying have there simulate physics on the client side, fix it with multicast~~

~~for some reason, there is no cached weapon definition set for the detached body parts when called equip weapon function~~



~~create a new common parent class for weapon base \& detachedbodypart and put the common functionalities like refreshweaponattachment, etc into it \& then in bpc combat, take it as equipped weapon~~



~~unable to pickup the dropped weapon is because of the simulate physics \& enabled gravity. maybe its not syncing when equipping weapon~~

~~detached body part's position is not synching maybe because of skeletal mesh.~~ 

~~maybe just don't use skeletal mesh for detached body part at all, it might fix many existing bugs~~

~~currently:~~

* ~~both server \& client are able to pickup a dropped weapon but its visual is still just lying there~~
* ~~client is not able to pickup dropped body parts~~
* ~~server is able to pickup dropped body parts but it looks like its position was not snapped to the socket. its maybe because its simulate physics \& collisions are still enabled even after pickup~~
* ~~sometimes, it doesn't go into spectating (maybe that's only when in lobby)~~
* ~~try disabling the camera's orient rotation when attacking, to stop player doing unnecessary rotations (only if it works)~~



allow reattaching the severed body part to own body if holding one

try if we can also replace the head body part to a new one while the player is alive



add picking and weapon switching animations



~~body parts are not visible after purchase in shop on client side (but they are actually there) (its because of the component replicates ON for the detached mesh, if we OFF it, it is visible correctly but we need it ON for syncing the position \& rotation of detached mesh)~~

&#x09;~~Fixed somehow by first keeping the component replicates ON by default for detached mesh \& turning if OFF only when spawning from the shop \& turning it back to ON when equipping it~~


~~weapon idle animations~~

shop ui

weapon specific attacks and animations

equipped weapons should be visible to player itself only

~~drop all equipped weapons when player dies~~

detach all the body parts when player dies due to grenade

change the camera vibration \& controller vibration for handgun recoil



~~weapon/item dropping input~~



add on screen blood \& vignette effect on damage

play thrilling bgm only when in fight



~~add controller vibrations~~

consider re-adding strong knockback on hit that makes the enemy fly back



way of inputting the player name using controller : for each character there is a separate input field and on each field when you press up/down button, the characters will go next/back like : B <- C -> D



post processing, especially in the result scene



**Note: for some reason, the "Item Data" in every shop item gets reset every time we reopen the UE**



### IMP: After retargeting all the animations, remove the MetaHumanBodyTracker plugin but incase keep its copy somewhere

