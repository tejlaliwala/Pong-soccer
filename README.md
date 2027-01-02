# Soccer pong

A 3D soccer game that plays like Pong. Open `index.html` to play. Ten modes: Classic, Timed, Penalties, Survival, Targets, Power-ups, Tournament, Crazy, 2 players and Hero levels. All of them except 2 players can also be played online against a friend.

- **Computer:** arrow keys, WASD or the mouse to run around your box, Esc or P to pause
- **Phone:** drag a finger anywhere to run
- **Sound:** real recordings of crowds, kicks and whistles, all free to use (see [SOUNDS.md](SOUNDS.md))
- **Graphics:** Auto, Low, Medium, High or Ultra, in Settings. Auto steps down by itself on slow devices
- **Day or night:** choose it in Settings (from the main menu or while paused), or press N on a computer

Each team has a keeper and four outfield players. Touch the ball gently to pass to a teammate, or run at it to shoot yourself: the faster you run, the harder it flies.

When a teammate has the ball, they run towards where you aim and you decide what happens next:

- **Shoot:** aim with the mouse and click, use left/right and Space, or drag and let go on a phone
- **Pass:** click or tap a teammate, press E, or use the Pass button, which plays it to the teammate with the blue ring
- **Pass back:** click or tap a teammate behind the ball (or your keeper), press Q, use the Pass back button, or pull down and let go on a phone

Defenders close down the player with the ball and win it if you wait too long.

Teams use real five-a-side formations (2-2 Box, 1-2-1 Diamond, 3-1 Pyramid, 1-1-2 Y, 1-3 Attack) and change them after goals and during play. A team that is losing tends to attack.

**Hero levels** are 30 short attacks. The game waits while you draw a line from the ball to a teammate or into the goal, then everyone moves. Curve the line to bend the ball, and press High ball (or H) to lift it over defenders. Each level has three stars, and a goal unlocks the next one. The levels are in the `HERO` list in `index.html`. Stars are saved in the browser.

Pick 1v1, 3v3 or 5v5 in the menu. In 1v1 the goals are smaller, you run anywhere in your own half and you kick the ball by running into it. The formations are the `SHAPES` lists in `index.html`.

The computer has nine levels, from 1 (Beginner) to 9 (Unbeatable?). Higher levels mark your players closer, cut out passes sooner, tackle faster and have a quicker keeper. Every number is in the `SKILLS` list in `index.html`.

To change the winning score, ball speed or difficulty, edit the settings at the top of the script in `index.html`.

Uses [three.js](https://threejs.org) r149 (MIT licence, see `three-LICENSE.txt`).

## Online

Press **Play a friend online**, pick a game, create it and send your friend the link. After each game the player who created it can pick another one. How each game works with a friend:

- **Classic, Power-ups, Crazy:** first to 5 goals
- **Timed:** the most goals in 2 minutes, and if it is a tie the next goal wins
- **Penalties:** 5 kicks each. One shoots, the other one is the keeper, then you swap
- **Survival:** the ball gets faster and faster. Let in 3 goals and you lose
- **Tournament:** the first to win two games gets the trophy. Each game is first to 3 goals
- **Targets:** both of you shoot at the same time, each on your own screen. The most points in 60 seconds wins
- **Hero levels:** both of you get the same 5 levels, each on your own screen, with 3 tries at each one. The most stars wins

The browser of the player who created the game runs the match and sends it to the other one. To make up for the delay, penalties at the friend's goal fly a little slower and the friend's keeper reaches a little further.

In **1v1, 3v3 and 5v5** both players are equal. Each browser works out the ball itself and runs its own team, so your kicks, passes, tackles and saves count on your screen at once. A kick travels with the moment it happened, and the other browser rolls the ball on from there. If both reach the ball before they hear of each other, the earlier touch counts. The player who defends a goal decides whether the ball went in. The host only counts the goals and starts each kick-off.

The box in the corner shows how long a message takes to your friend and back, and whether it goes through a relay.

Online games connect the two browsers directly with [PeerJS](https://peerjs.com) 1.5.4 (MIT licence, see `peerjs-LICENSE.txt`). Its free public service introduces the players to each other. When a direct link is not possible, moves go through a free public MQTT service instead (EMQX or HiveMQ).

The full match with joysticks (`match`) is switched off: its code is still in `index.html`, but it has no button.

## Credits

`people.js` holds the players and the crowd:

- Bodies, faces, hair and clothes are made from [MakeHuman](http://www.makehumancommunity.org) assets, released under CC0.
- Running and kicking come from the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu), in the BVH conversion by Bruce Hahne. The database was created with funding from NSF EIA-0196217.
