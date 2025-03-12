# CharacterController

玩家、敌人、NPC 等都是 Character，一个 Character 可由多个组件来构成。

## 组件

### Model

将 Character 的共享数据放在 Model 中

可包含如下部分：

- Stats
- Buff
- Position

### Move

控制 Character 的移动

### Attacker

控制 Character 的攻击

### Damageable

控制 Character 的受伤

### FSM

控制 Character 的状态切换
