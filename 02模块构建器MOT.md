# MOT 模块构建器使用指南

MOT 是一款 Python 工具，用于构建和维护符合小豆 mcfunction 对象规范的模块。本文以子弹模块 `my_bullet` 为例，介绍如何生成接口、编写和测试子弹逻辑，以及在新增字段后同步接口。

## 1. 安装与启动 MOT

安装前，请确认电脑上已安装 **Python 3.8 或更高版本**。

在命令行中安装 MOT：

```shell
pip install mcf-mot
```

在任意存放 `.mcfunction` 文件的模块目录中，右键打开命令行窗口，运行以下命令：

```shell
mot
```

如果能进入 MOT 命令行，说明安装成功。输入 `stop` 退出。

## 2. 用通用模板构建子弹模块

MOT 为不同类型的对象提供了预设的**记忆模板**。模板规定了如何在 `.doc.mcfo` 中描述临时对象，也提供了相关接口和内部函数的基础配置。

本例使用 MOT 内置的通用对象模板 `std_mem`。

### 创建模块目录和对象描述文件

新建命名空间 `test`，使模块目录的路径为 `test/function/my_bullet/`。在模块目录中右键打开命令行窗口，运行 `mot`，然后依次输入：

```text
push std_mem
mcfo
```

### 定义子弹的位置和速度

打开刚生成的 `.doc.mcfo`，在临时对象 `_this` 中定义两个三维向量：位置 `coord` 和速度 `velocity`。编辑后保存文件。

```text
_this:{
    coord:{
        <x,int,1w>,
        <y,int,1w>,
        <z,int,1w>
    },
    velocity:{
        <vx,int,1w>,
        <vy,int,1w>,
        <vz,int,1w>
    }
}
```

### 生成并同步接口

回到 MOT 命令行，依次执行：

```text
run
init
cre _consts _class _zero _proj _model set_operation init_operation
sync
stop
pop
stop
```

`init` 创建常用接口，`cre` 从 `std_mem` 中补充本例需要的接口和内部函数，`sync` 同步函数代码。最后三条命令依次结束本次构建、弹出记忆模板并退出 MOT。

## 3. 编写子弹逻辑

### `_new`：生成实例

`_new` 生成实例后，先调用 `set`，再调用 `set_operation` 对新实例执行额外操作。

```mcfunction
#test:my_bullet/_new
# 使用数据模板生成实体对象
# 输入数据模板：storage test:io input
# 输入执行位置
# 输出 @e[tag=result,limit=1]

tag @e[tag=result] remove result
summon marker ~ ~ ~ {Tags:["test_my_bullet", "result"],CustomName:"test_my_bullet"}
execute as @e[tag=result,limit=1] run function test:my_bullet/set
execute as @e[tag=result,limit=1] run function test:my_bullet/set_operation
```

如果希望逻辑实例留在原点，不随子弹的逻辑坐标移动，请对 `_new` 做两处修改：

1. 删除函数头中的 `# 输入执行位置`。
2. 将 `summon` 命令中的 `~ ~ ~` 改为 `0 0 0`，其余参数不变。

### `main`：更新位置并显示子弹

`main` 先用 `_get` 读取实例数据，再根据重力更新速度、根据速度更新位置。随后将坐标写入 `storage math:io xyz`，让世界实体调用 `particle` 显示子弹，最后用 `_store` 保存更新后的数据。

```mcfunction
#test:my_bullet/main
# test:my_bullet/tick调用
# 实体对象主程序

function test:my_bullet/_get
# 子弹重力
scoreboard players operation vy int += test_my_bullet_g int
# 子弹步进
scoreboard players operation x int += vx int
scoreboard players operation y int += vy int
scoreboard players operation z int += vz int
# 世界实体访问子弹逻辑坐标
execute store result storage math:io xyz[0] double 0.0001 run scoreboard players get x int
execute store result storage math:io xyz[1] double 0.0001 run scoreboard players get y int
execute store result storage math:io xyz[2] double 0.0001 run scoreboard players get z int
execute as 0-0-0-0-0 run function test:my_bullet/particle
function test:my_bullet/_store
```

### `particle`：在子弹位置生成粒子

世界实体先移动到子弹的逻辑位置，生成火焰粒子后再回到原点。

```mcfunction
#test:my_bullet/particle
# test:my_bullet/main调用

# 写入逻辑位置
data modify entity @s Pos set from storage math:io xyz
execute at @s run particle minecraft:flame

# 区块安全
tp @s 0 0 0
```

### `_consts`：设置重力常量

在 `_consts` 中将 `main` 使用的重力常量 `test_my_bullet_g` 设为 `75`：

```mcfunction
#test:my_bullet/_consts
# 创建常量

scoreboard players set test_my_bullet_g int 75
```

## 4. 测试子弹的生成与移动

### 创建测试函数

在模块目录中重新打开命令行窗口，依次执行以下命令，创建 `test/spawn`：

```text
mot
push std_mem
run
cre test/spawn
sync
stop
pop
stop
```

### 编写测试函数

在 `test/spawn` 中写入以下代码。测试函数初始化模块后，依次执行三步：

1. 在临时对象中设置子弹的初始位置和速度。
2. 用 `_model` 生成数据模板，再将模板传给 `_new` 创建实例。
3. 将 `main` 注册为实例的主程序，并将 `killtime` 设为 `120`。

```mcfunction
#test:my_bullet/test/spawn
# 玩家在聊天栏运行测试

# 初始化本模块
function test:my_bullet/init

# 设置初始位置
execute anchored eyes run tp 0-0-0-0-0 ^ ^ ^0.5
data modify storage math:io xyz set from entity 0-0-0-0-0 Pos
execute store result score x int run data get storage math:io xyz[0] 10000
execute store result score y int run data get storage math:io xyz[1] 10000
execute store result score z int run data get storage math:io xyz[2] 10000

# 设置初始速度
execute positioned 0.0 0.0 0.0 run tp 0-0-0-0-0 ^ ^ ^0.85
data modify storage math:io xyz set from entity 0-0-0-0-0 Pos
execute store result score vx int run data get storage math:io xyz[0] 10000
execute store result score vy int run data get storage math:io xyz[1] 10000
execute store result score vz int run data get storage math:io xyz[2] 10000

# 用 _model 生成数据模板，再用 _new 创建实例
function test:my_bullet/_model
data modify storage test:io input set from storage test:io result
function test:my_bullet/_new
# 生成的实例为返回值 @e[tag=result,limit=1]

# 实例调度主程序
execute as @e[tag=result,limit=1] run function marker_control:data/_get
data modify storage marker_control:io result.tick_func set value "test:my_bullet/main"
execute as @e[tag=result,limit=1] run function marker_control:data/_store
tag @e[tag=result,limit=1] add entity_ticked

# 设置实例清除时间
scoreboard players set @e[tag=result,limit=1] killtime 120
```

### 运行测试

在游戏聊天栏中输入：

```text
/function test:my_bullet/test/spawn
```

> 世界实体 `0-0-0-0-0`、`storage math:io xyz`、`marker_control` 模块和 `killtime` 的用法将在《03 基础模块》中介绍。

## 5. 维护模块：新增字段并同步接口

### 修改临时对象

以新增爆炸半径 `explode_radius` 为例。在 `.doc.mcfo` 中，将它与 `coord`、`velocity` 并列写入 `_this`，然后保存文件：

```text
_this:{
    coord:{
        <x,int,1w>,
        <y,int,1w>,
        <z,int,1w>
    },
    velocity:{
        <vx,int,1w>,
        <vy,int,1w>,
        <vz,int,1w>
    },
    explode_radius:<explode_radius,int,1w>
}
```

### 重新同步数据接口

在模块目录中打开命令行窗口，依次执行：

```text
mot
push std_mem
run
unprotect_data
sync
stop
pop
stop
```

这里的 `unprotect_data` 会将对象的**所有数据接口**移出保护白名单，随后 `sync` 会重新同步这些接口。

同步后，打开 `init`、`_get`、`_store`、`_zero`、`_proj` 和 `_model`，检查这些接口是否都已包含 `explode_radius`。

### 初始化函数合并

每个模块都有`init`初始化函数，我们应当把它们合并进命名空间的`_init`函数中统一调用。

新建`test:_init`

```mcfunction
#test:_init
# 初始化test命名空间

# 初始化各个子模块
function test:my_bullet/init
```