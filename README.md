# Space Invaders Recreation

The recreation is a simplified version of the game, where enemies shoot at your tent, and you must eliminate the enemies. (`E` to shoot)

### Singleton and Factory
For this requirement, the Enemy Spawner is acting as a Factory, since all the enemy instantiation, and (de)activation logic lives in this blueprint. It could also be considered a singleton, since only 1 of this Blueprint is ever meant to exist in the world.

<img width="700" src="https://github.com/user-attachments/assets/8c974969-998a-4e7f-bb1b-d37f812b6dec" />


### Observer & State
The 2 functions are stuck in a permanent loop, subscribed to each others' completions, and only run when one another completes. Essentially, the "On Success" control flow pin is acting like a "callback" of sorts, and the 2 functions call each other, eliminating the need for a polling system.

<img width="600" src="https://github.com/user-attachments/assets/f00f4780-6a59-46a3-8a83-fc14cca608d7" />


### Dirty Flag and Object Pooling
The object pooling system is built from the ground up, and extremely simple. The array is filled at runtime, and if an actor is no longer needed, it is teleported super duper far away. This gets the job done without too much overhead.

<img width="800" src="https://github.com/user-attachments/assets/1c3b29af-c12d-4ac5-b564-c1c870994551" />

#### SpawnEnemy
<img width="800" src="https://github.com/user-attachments/assets/60b25aca-f457-4eef-8cbb-751deecce708" />

#### DespawnEnemy
<img width="800" src="https://github.com/user-attachments/assets/1ed53d7f-5e1e-4506-84ac-551cfecb9e49" />

#### Self-destruct code
Each `BP_Enemy` is marked with a few things (e.g. its index, isActive status and a reference to its parent pool) that allows it to destroy itself when a bullet hits it.
<img width="800" src="https://github.com/user-attachments/assets/22c2a14c-8554-40dc-9e36-fbd5f3c7f1de" />

### Plugin
Unfortunately, there just wasn't enough time to include a proper plugin or DLL.
