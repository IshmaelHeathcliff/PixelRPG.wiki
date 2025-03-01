# CharacterController

玩家、敌人、NPC等都是Character，一个Character可由多个组件来构成。

## 组件

### Model

将Character的共享数据放在Model中

可包含如下部分：
- Stats
- Buff
- Position

### Move

控制Character的移动

### Attacker

控制Character的攻击

### Damageable

控制Character的受伤

### FSM

控制Character的状态切换