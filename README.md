# Soccer pong

A 3D soccer game that plays like Pong. Open `index.html` to play. Eleven modes: Hero levels, Classic, Timed, Penalties, Survival, Targets, Power-ups, Tournament, Crazy, 2 players and online against a friend.

- **Computer:** arrow keys, WASD or the mouse to run around your box, Esc or P to pause
- **Phone:** drag a finger anywhere to run
- **Day or night:** tap the moon or sun on the home screen, choose it in Settings, or press N on a computer

Each team has a keeper and four outfield players. Touch the ball gently to pass to a teammate, or run at it to shoot yourself: the faster you run, the harder it flies.

When a teammate has the ball, they run towards where you aim and you decide what happens next:

- **Shoot:** aim with the mouse and click, use left/right and Space, or drag and let go on a phone
- **Pass:** click or tap a teammate, press E, or use the Pass button, which plays it to the teammate with the blue ring
- **Pass back:** click or tap a teammate behind the ball (or your keeper), press Q, use the Pass back button, or pull down and let go on a phone

Defenders close down the player with the ball and win it if you wait too long.

Teams use real five-a-side formations (2-2 Box, 1-2-1 Diamond, 3-1 Pyramid, 1-1-2 Y, 1-3 Attack) and change them after goals and during play. A team that is losing tends to attack.

**Hero levels** are 30 short attacks. The game waits while you draw a line from the ball to a teammate or into the goal, then everyone moves. Curve the line to bend the ball, and press High ball (or H) to lift it over defenders. Each level has three stars, and a goal unlocks the next one. The levels are in the `HERO` list in `index.html`. Stars are saved in the browser.

Pick 1v1, 3v3 or 5v5 in the menu. In 1v1 you run anywhere in your own half and keep the ball with a gentle touch. The formations are the `SHAPES` lists in `index.html`.

The computer has nine levels, from 1 (Beginner) to 9 (Unbeatable?). Higher levels mark your players closer, cut out passes sooner, tackle faster and have a quicker keeper. Every number is in the `SKILLS` list in `index.html`.

To change the winning score, ball speed or difficulty, edit the settings at the top of the script in `index.html`.

Uses [three.js](https://threejs.org) r149 (MIT licence, see `three-LICENSE.txt`).

Online games connect the two browsers directly with [PeerJS](https://peerjs.com) 1.5.4 (MIT licence, see `peerjs-LICENSE.txt`). Its free public service introduces the players to each other. When a direct link is not possible, moves go through a free public MQTT service instead (EMQX or HiveMQ).

## Credits

`people.js` holds the players and the crowd:

- Bodies, faces, hair and clothes are made from [MakeHuman](http://www.makehumancommunity.org) assets, released under CC0.
- Running and kicking come from the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu), in the BVH conversion by Bruce Hahne. The database was created with funding from NSF EIA-0196217.
