# Soccer pong

A 3D soccer game that plays like Pong. Open `index.html` to play. Ten modes: Classic, Timed, Penalties, Survival, Targets, Power-ups, Tournament, Crazy, 2 players and online against a friend.

- **Computer:** arrow keys, WASD or the mouse to run around your box, Esc or P to pause
- **Phone:** drag a finger anywhere to run

Touch the ball gently to pass to one of your two teammates, then aim their shot at the goal: mouse and click, left/right and Space, or drag and let go on a phone. Run at the ball to shoot yourself: the faster you run, the harder it flies.

To change the winning score, ball speed or difficulty, edit the settings at the top of the script in `index.html`.

Uses [three.js](https://threejs.org) r149 (MIT licence, see `three-LICENSE.txt`).

Online games connect the two browsers directly with [PeerJS](https://peerjs.com) 1.5.4 (MIT licence, see `peerjs-LICENSE.txt`). Its free public service introduces the players to each other. When a direct link is not possible, moves go through a free public MQTT service instead (EMQX or HiveMQ).

## Credits

`people.js` holds the players and the crowd:

- Bodies, faces, hair and clothes are made from [MakeHuman](http://www.makehumancommunity.org) assets, released under CC0.
- Running and kicking come from the [CMU Graphics Lab Motion Capture Database](http://mocap.cs.cmu.edu), in the BVH conversion by Bruce Hahne. The database was created with funding from NSF EIA-0196217.
