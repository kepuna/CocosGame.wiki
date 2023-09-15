 
我们的游戏一共有3个场景：
* 第一个是资源加载场景
<img width="269" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5ba424cc-2986-477c-a919-506e09f240dc">

* 第二个是游戏开始的场景
<img width="261" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/2ce08ca7-6d5c-45ee-b062-2efa406507ef">


* 第三个是真正游戏的场景
<img width="263" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/31ba3348-b00a-4a96-8d9a-40930435250b">

## ✅ 02-[使用Widget、Layout组件完成UI布局](https://www.bilibili.com/video/BV1JL4y1M7Y4?p=2)


创建空节点：Controller节点，给它添加一个UI组件：Layout；再加一个Weight组件，让它靠在屏幕下方

<img width="1279" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/09f11822-0a59-4e36-ac92-e45cb963d0d6">

* `ResizeMode` 改成CONTANER ，表示子节点会把父容器撑开
* `AffectedByScale` 代表是否受放大影响，这里☑️
* `SpacingX` 和`SpacingY` 是调节item之间的间距


接着选中6个item，给他们添加button组件，并设置按钮缩放效果：

<img width="304" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b964f86f-140c-484b-a48a-67f0152bf4a8">

## ✅ [03 - 定义TileMap瓦片地图二维数据和类型](https://www.bilibili.com/video/BV1JL4y1M7Y4?p=3)

瓦片地图直接用作者做好的：

<img width="300" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/fc365f88-5748-4176-b649-7fc4b7ed2f4f">

因为我们的关卡，不光有瓦片地图信息， 还有玩家信息，敌人信息… 所以我们可以把它封装成一个关卡信息，叫Level，然后再把这个Level暴露出去，供外界使用:

<img width="853" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/cdfb172c-b50c-408c-ba0e-93e99be75f0c">


因为我们的游戏会有很多关卡，所以这里也在建立一个`index.ts`的入口文件来导入所有的关卡。再将所有的关卡都暴露出去，这样就有一个统一的入口：

```typescript
// 文件路径 levels/index.ts

import { TILE_TYPE_ENUM } from "../enums";
import level1 from "./level1";

// 接口
export interface ITile {
    src: number | null,
    type: TILE_TYPE_ENUM | null,
}

export interface ILevel {
    mapInfo: Array<Array<ITile>> // mapInfo：是个二维数组
}

const Levels = {
    level1
    // ...之后每增加一个level的关卡都在这里导入即可
}
export default Levels
```

* 最好都指定一下ts的数据类型，这样才会有自动补全提示
* 我们地图可能是空的，它可能有的地方没有对着瓦片，所以可能是null， 所以要写成 ` src:number｜null` 

同样，定义一个 ILevel 接口，把这个ILevel类型赋给我们的level，这样就会有类型提示了：

```typescript
// 文件路径 levels/level1.ts
const Level: ILevel = {
    mapInfo
}
```

## ✅ [04 - 根据数据动态生成TileMap瓦片地图](https://www.bilibili.com/video/BV1JL4y1M7Y4?p=4)


因为地图时动态生成，所以需要往Canvas上挂在一个脚本：`BattleManager.ts` ; 创建一个脚本 TileMapManager，专门负责管理TileMap的逻辑

```typescript
// 文件 TileMapManager.ts
@ccclass
export default class TileMapManager extends cc.Component {
    // 实现init方法: 导入之前定义的瓦片Levels/..
    init() {
        const level = Levels[`level${1}`]
        console.log(level);
    }
}

// 文件 BattleManager.ts
@ccclass
export default class BattleManager extends cc.Component {
    start() {
        this.generateTileMap()
    }
    // 生成瓦片地图
    generateTileMap() {
        // 创建舞台：因为人物和地图都是放在同一个容器，这个容器叫做舞台（`stage`）
        const stage: cc.Node = new cc.Node()
        stage.setParent(this.node)

        const tileMap: cc.Node = new cc.Node()
        tileMap.setParent(stage)

        const tileMapManager = tileMap.addComponent(TileMapManager)
        tileMapManager.init()
    }
}
```

<img width="631" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b68559d9-69e4-4204-afb3-fb729ad6bea9">

到这里，地图信息已经拿到了，接着就可以根据这个二维数组去渲染了

```typescript
@ccclass
export default class TileMapManager extends cc.Component {
    // 实现init方法: 导入之前定义的瓦片Levels/..
    async init() {
        const { mapInfo } = Levels[`level${1}`]
        const spriteFrames = await this.loadRes() // 要awiat这个loadRes, init要改成async
        for (let i = 0; i < mapInfo.length; i++) {
            const column = mapInfo[i];
            for (let j = 0; j < column.length; j++) {
                const item = column[j];
                // 因为瓦片地图有一些是空的，所以对空的进行跳过
                if (item.src === null || item.type === null) {
                    continue
                }
                const imgSrc = `tile (${item.src})`
                let node = new cc.Node(); // 创建一个节点
                let sprite = node.addComponent(cc.Sprite);
                sprite.spriteFrame = spriteFrames.find(v => v.name === imgSrc) || spriteFrames[0]
                // 这里必须把 Sprite.SizeMode 设置成 CUSTOM ，不然修改 setContentSize 不起作用
                sprite.sizeMode = cc.Sprite.SizeMode.CUSTOM

                node.setPosition(i * TILE_WIDTH, -j * TILE_HEIGHT)
                node.setContentSize(TILE_WIDTH, TILE_HEIGHT)
                this.node.addChild(node);
            }
        }
    }

    loadRes() {
        return new Promise<cc.SpriteFrame[]>((resolve, reject) => {
            // cc.SpriteAtlas 加载plist类型文件
            cc.resources.loadDir('ui/tile/tile', cc.SpriteAtlas, function (err, atlas: cc.SpriteAtlas[]) {
                if (err) {
                    console.error('Failed to load plist file:', err);
                    reject(err)
                    return
                }
                const spriteAtlas = atlas[0]
                // 获取plist下的 SpriteFrames 图集
                const spriteFrames = spriteAtlas.getSpriteFrames()
                resolve(spriteFrames)
            })
        });
    }
}

```

<img width="379" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/79f2300b-9bb3-4b04-8a89-28ca7b695236">


## ✅ 05- 定义TileManager 分离生成逻辑

新建脚本：TIleManeger.js 

```typescript
const { ccclass, property } = cc._decorator;

export const TILE_WIDTH = 55
export const TILE_HEIGHT = 55

@ccclass
export default class TileManager extends cc.Component {
    init(spriteFrame: cc.SpriteFrame, i: number, j: number) {
        const sprite = this.node.addComponent(cc.Sprite)
        sprite.spriteFrame = spriteFrame
        // 这里必须把 Sprite.SizeMode 设置成 CUSTOM ，不然修改 setContentSize 不起作用
        sprite.sizeMode = cc.Sprite.SizeMode.CUSTOM

        this.node.setPosition(i * TILE_WIDTH, -j * TILE_HEIGHT)
        this.node.setContentSize(TILE_WIDTH, TILE_HEIGHT)
    }
}
```

修改TileMapManager脚本如下：

<img width="1053" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/d9a60ec6-4e4a-478a-af06-462c18378022">


接着，就是对地图进行适配。首先这个地图，左下角是它的原点。 我们只要让它偏移地图的一半，这样地图就居中了。 怎么实现？

* 首先获取地图的大小。地图信息在TileMapManager
* 在BattleManager 中没有很好的办法拿到这些信息。 因此，需要一个数据中心：DataManager.ts，来存放这些通用的数据。 

## ✅ DataManager数据中心

新建Runtime文件夹，用来存放一些单例.

```typescript
//  DataManager 单例类 
import { ITile } from "../script/levels";

class DataManager {
    mapInfo: Array<Array<ITile>>
    mapRowCount: number
    mapColumnCount: number
}

export const DataManagerInstance = new DataManager()
```

数据单例定义好后， 在需要的地方给这个单例`存数据`:

<img width="958" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/09d5106c-5e4d-4b8d-9029-23997eefeee3">

<img width="868" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/f89421c9-a76a-4c23-bcc3-7ba6ae96fa84">

地图位置展示就好了：

<img width="375" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/7462ab96-9bef-4dea-b081-100c6e9b49c8">


## ✅ 使用泛型单例模式，优化DataManager

新建基类 Singleton.ts 

```typescript
export default class Singleton {
    private static _instance: any = null

    static GetInstance<T>(): T {
        if (this._instance === null) {
            this._instance = new this()
        }
        return this._instance
    }
}
```

然后，让DataManager继承自它：

<img width="714" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/33dadf0c-953b-4fd0-aab4-915884f397d5">


改造BattleManager:

<img width="919" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/3d4e9bab-e83d-4fc2-b8e3-433cd021cf15">

<img width="742" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/05e8700c-350e-49a0-83ab-190829eff7e1">

改造TileMapManager:

<img width="996" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/a00f79a5-2e3f-49f8-9feb-739eb84610c8">

这个loadRes现在是写在TileMapManager中，其实我们应该创建一个ResourceManager， 来统一资源的导入管理。  

```typescript
// ResourceManager.ts 
export default class ResourceManager extends Singleton {
    static get Instance() {
        return super.GetInstance<ResourceManager>()
    }

    // 'ui/tile/tile'
    loadPlist(path: string) {
        return new Promise<cc.SpriteFrame[]>((resolve, reject) => {
            // cc.SpriteAtlas 加载plist类型文件
            cc.resources.loadDir(path, cc.SpriteAtlas, function (err, atlas: cc.SpriteAtlas[]) {
                if (err) {
                    console.error('Failed to load plist file:', err);
                    reject(err)
                    return
                }
                const spriteAtlas = atlas[0]
                // 获取plist下的 SpriteFrames 图集
                const spriteFrames = spriteAtlas.getSpriteFrames()
                resolve(spriteFrames)
            })
        });
    }
}
```

➡️ 随机瓦片样式

地图的样式，有一定的随机性。 比如地面的瓦片样式有4种，可以随机生成地面的样式

<img width="767" alt="Pasted Graphic 37" src="https://github.com/kepuna/CocosGame/assets/9129983/60f564ed-56bf-493e-930a-b65b92aee6c1">


```typescript
// Utils.ts
// 随机范围(生成start到end间的一个随机数)
export const randomByRange = (start: number, end: number) => {
    return Math.floor(start + (end - start) * Math.random())
}
```


修改 TileMapManager.ts 文件。修改 const imgSrc = `tile (${item.src})` 的随机性：

<img width="617" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/3a480b9d-16cc-4c44-81fd-6cda532a98f5">

结果如下：

<img width="360" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/e18e4b55-6574-4ee2-983a-e03592543dff">


## ✅ 定义EventManager事件中心


点击下面6个按钮，进行地图的切换， 那么点击按钮怎么和舞台进行交互？比较优雅的方式：通过定义一个EventManager事件中心，实现发布订阅模式。

```typescript
import Singleton from "../base/Singleton";

interface IItem {
    func: Function,
    ctx: unknown
}

export default class EventManager extends Singleton {
    static get Instance() {
        return super.GetInstance<EventManager>()
    }

    private eventDict: Map<string, Array<IItem>> = new Map()

    // 注册事件. ctx:上下文
    on(eventName: string, func: Function, ctx?: unknown) {
        if (this.eventDict.has(eventName)) {
            this.eventDict.get(eventName).push({ func, ctx })
        } else {
            this.eventDict.set(eventName, [{ func, ctx }])
        }
    }

    off(eventName: string, func: Function) {
        if (this.eventDict.has(eventName)) {
            // ???  findIndex
            const index = this.eventDict.get(eventName).findIndex(i => i.func === func)
            index > -1 && this.eventDict.get(eventName).splice(index, 1)
        }
    }

    emit(eventName: string, ...parmas: unknown[]) {
        if (this.eventDict.has(eventName)) {
            this.eventDict.get(eventName).forEach(({ func, ctx }) => {
                ctx ? func.apply(ctx, parmas) : func(...parmas)
            })
        }
    }
    clear() {
        this.eventDict.clear()
    }
}
```


## ✅ 通过EventManager实现关卡切换

需要在DataManager中定义一个字段 levelIndex，标记关卡等级

在`BattleManager` 中定义切换下一关的方法：

<img width="520" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/2cacfeec-40ea-4cae-8efa-3a31d9571039">

定义事件枚举：

```typescript
// 事件枚举
export enum EVENT_ENUM {
    NEXT_LEVEL = "NEXT_LEVEL",
}
```

接着，在 BattleManager中绑定事件：

```typescript
onLoad() {
    EventManager.Instance.on(EVENT_ENUM.NEXT_LEVEL, this.nextLevel, this)
}
onDestroy() {
    EventManager.Instance.off(EVENT_ENUM.NEXT_LEVEL, this.nextLevel)
}
```

在 `ControllerManager`脚本绑定到`Controller`节点上，

给某个button绑定事件

<img width="437" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/f37fa2aa-1cf0-4238-817f-f2ee36cff8b8">

点击按钮时，通过 ControllerManager中handleControl触发事件

```typescript
@ccclass
export default class ControllerManager extends cc.Component {
    handleControl() {
        EventManager.Instance.emit(EVENT_ENUM.NEXT_LEVEL)
    }
}
```

还有一点，需要在切换下一个关卡前，清理下之前的关卡数据：

```typescript
// 清空下关卡
clearLevel() {
    this.stageNode.destroyAllChildren()
    DataManager.Instance.reset()
}
```

<img width="363" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/543bfbb8-81aa-4002-b10f-4cba4ff3620e">

## ✅ Animation可视化编辑实现Player人物渲染

如果每次手动拖拽来编辑动画，1个人物有4个方向，每个方向10几组动画，非常繁琐。所以一般都是用程序来实现人物渲染。

## ✅ Animation程序化编辑实现Player人物渲染

在BattleManager中生成Player

<img width="702" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/fb5e2a45-943e-410d-a3a2-10b58de7650e">


<img width="1031" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/4e72bdc4-c19d-42b2-889a-c1e7ad73cf2b">


## ✅ Player 人物的移动

```typescript 
   async init() {
        await this.render()
        EventManager.Instance.on(EVENT_ENUM.PLAYER_CTRL, this.move, this)
    }

    move(inputDirection: CONTROLLER_ENUM) {
        if (inputDirection === CONTROLLER_ENUM.TOP) {
            this.targetY -= 1
        } else if (inputDirection === CONTROLLER_ENUM.BOTTOM) {
            this.targetY += 1
        } else if (inputDirection === CONTROLLER_ENUM.LEFT) {
            this.targetX -= 1
        } else if (inputDirection === CONTROLLER_ENUM.RIGHT) {
            this.targetX += 1
        }
    }
```

## ✅ FSM 有限状态机

<img width="919" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5dfb45f5-792e-4285-bbde-0f2302d821b7">

定义一个 PlayerStateMachine.ts 

* 需要一个参数列表和一个状态机列表

```typescript
// PlayerStateMachine.ts 
type ParamsValueType = boolean | number

export interface IParamsValue {
    type: FSM_PARAMS_TYPE_ENUM,
    value: ParamsValueType
}

//.....

// 有限状态机 参数列表
params: Map<string, IParamsValue> = new Map()
// 状态机列表
stateMachines: Map<string, State> = new Map()
// 当前State
private _currentState: State = null
```

我们的状态切换，是根据当前是什么状态和参数，来决定下一个State，所以需要当前的State。给_currentState增加get和set方法。

通过上图可知，每一个State都会有播放动画的能力，所以它需要知道自己的AnimationClip ， 比如是idle的clip，还是attack的clip ？

```typescript

export default class State {
    private animationClip: cc.AnimationClip = null;
    constructor(
        private fsm: PlayerStateMachine,
        private path: string,
        private wrapMode: cc.WrapMode = cc.WrapMode.Normal) {
        this.init()
    }
    async init() {

        // 为animation组件添加动画剪辑，并设置动画的各个属性。
        // frames 这是一个 SpriteFrame 的数组； 每秒多少帧
        this.animationClip = cc.AnimationClip.createWithSpriteFrames(spriteFrames, SECOND_FRAMES);
        this.animationClip.name = this.path
        this.animationClip.duration = spriteFrames.length * ANIMATION_SPEED // 这个动画剪辑的周期
        this.animationClip.wrapMode = this.wrapMode;
    }
    
    run() {
       // 执行动画
    }
}
```

接下来，初始化参数列表和状态机列表

```typescript
// PlayerStateMachine.ts 

async init() {
        // animation 组件
        this.animationComponent = this.addComponent(cc.Animation)
        // 初始化参数列表
        this.initParams()
        // 初始化状态机列表
        this.initStateMachine()

        await Promise.all(this.waitingList)
}
initParams() {
        this.params.set(PARAMS_NAME_ENUM.IDEL, getInitParamsTrigger())
        this.params.set(PARAMS_NAME_ENUM.TURN_LEFT, getInitParamsTrigger())
}
initStateMachine() {
        this.stateMachines.set(PARAMS_NAME_ENUM.IDEL, new State(this, 'ui/player/idle/top/idle', cc.WrapMode.Loop))
        this.stateMachines.set(PARAMS_NAME_ENUM.TURN_LEFT, new State(this, 'ui/player/turnleft/top/turnleft', cc.WrapMode.Normal))
}
```

接着，就要定义两个状态之间的Transtion（就是判断条件）

```typescript
// PlayerStateMachine.ts 
run() {
        switch (this.currentState) {
            case this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT):
            case this.stateMachines.get(PARAMS_NAME_ENUM.IDEL):
                if (this.params.get(PARAMS_NAME_ENUM.TURN_LEFT)) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT)
                } else if (this.params.get(PARAMS_NAME_ENUM.IDEL)) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                }
                break;
            default:
                this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                break;
        }
}
```

* 先判断当前处于什么状态

<img width="612" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c41cdc49-b2c1-4981-b236-12335a3e128a">

我们无法保证 setParams这段设置，一定是在 init后执行。因为init的内部包含了一段异步的逻辑， 就是State的资源加载逻辑是异步的：

```typescript
// State.ts 
const spriteFrames = await ResourceManager.Instance.loadPlist(this.path)
```

所以，应该把 `ResourceManager.Instance.loadPlist(this.path)` 这段资源加载逻辑，放到一个Promise 的list里面，等到所有的资源都加载完了，我们再退出  `PlayerStateMachine` 的 `initStateMachine` 方法。所以定义一个 Promis list 的数组

```typescript
// PlayerStateMachine
waitingList: Array<Promise<cc.SpriteFrame[]>> = []
```

<img width="907" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/f52c2175-7e2e-4fe5-bb56-ff08d51768c3">

<img width="1122" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/2c1d2b3d-ea0c-4def-8b17-c5c502a0808a">

最后整体的代码

PlayerStateMachine.ts
```typescript
import State from "../../base/State";
import { FSM_PARAMS_TYPE_ENUM, PARAMS_NAME_ENUM } from "../enums";

const { ccclass, property } = cc._decorator;

type ParamsValueType = boolean | number

export interface IParamsValue {
    type: FSM_PARAMS_TYPE_ENUM,
    value: ParamsValueType
}

export const getInitParamsTrigger = () => {
    return {
        type: FSM_PARAMS_TYPE_ENUM.TRIGGER,
        value: false
    }
}

@ccclass
export default class PlayerStateMachine extends cc.Component {

    // 当前State
    private _currentState: State = null

    // 有限状态机 参数列表
    params: Map<string, IParamsValue> = new Map()
    // 状态机列表
    stateMachines: Map<string, State> = new Map()
    // 动画组件
    animationComponent: cc.Animation = null

    // Promise list
    waitingList: Array<Promise<cc.SpriteFrame[]>> = []

    getParams(paramName: string) {
        if (this.params.has(paramName)) {
            return this.params.get(paramName).value
        }
    }

    setParams(paramName: string, value: ParamsValueType) {
        if (this.params.has(paramName)) {
            this.params.get(paramName).value = value
            this.run()
        }
    }

    get currentState() {
        return this._currentState
    }
    set currentState(newState) {
        this._currentState = newState
        this.currentState.run()
    }

    async init() {
        // animation 组件
        this.animationComponent = this.addComponent(cc.Animation)
        // 初始化参数
        this.initParams()
        // 初始化状态机
        this.initStateMachine()

        await Promise.all(this.waitingList)
    }
    initParams() {
        this.params.set(PARAMS_NAME_ENUM.IDEL, getInitParamsTrigger())
        this.params.set(PARAMS_NAME_ENUM.TURN_LEFT, getInitParamsTrigger())
    }
    initStateMachine() {
        this.stateMachines.set(PARAMS_NAME_ENUM.IDEL, new State(this, 'ui/player/idle/top/idle', cc.WrapMode.Loop))
        this.stateMachines.set(PARAMS_NAME_ENUM.TURN_LEFT, new State(this, 'ui/player/turnleft/top/turnleft', cc.WrapMode.Normal))
    }

    run() {
        switch (this.currentState) {
            case this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT):
            case this.stateMachines.get(PARAMS_NAME_ENUM.IDEL):
                if (this.params.get(PARAMS_NAME_ENUM.TURN_LEFT)) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT)
                } else if (this.params.get(PARAMS_NAME_ENUM.IDEL)) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                }
                break;
            default:
                this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                break;
        }
    }
}

```

PlayerManager.ts
```typescript

@ccclass
export default class PlayerManager extends cc.Component {

    private x: number = 0
    private y: number = 0
    private targetX: number = 0
    private targetY: number = 0
    private readonly speed = 1 / 10 // 移动速度
    fsm: PlayerStateMachine

    async init() {
        // 添加sprite组件
        const sprite = this.node.addComponent(cc.Sprite)
        sprite.sizeMode = cc.Sprite.SizeMode.CUSTOM
        sprite.node.setContentSize(TILE_WIDTH * 4, TILE_HEIGHT * 4)

        // Player 的状态机
        this.fsm = this.addComponent(PlayerStateMachine)
        await this.fsm.init()
        // 最初让人物是idle动画
        this.fsm.setParams(PARAMS_NAME_ENUM.IDEL, true)

        EventManager.Instance.on(EVENT_ENUM.PLAYER_CTRL, this.move, this)
    }

    update() {
        this.updateXY()
        this.node.setPosition(this.x * TILE_WIDTH - TILE_WIDTH * 1.5, -this.y * TILE_HEIGHT + TILE_HEIGHT * 1.5)
    }

    updateXY() {
        if (this.targetX < this.x) {
            this.x -= this.speed
        } else if (this.targetX > this.x) {
            this.x += this.speed
        }

        if (this.targetY < this.y) {
            this.y -= this.speed
        } else if (this.targetY > this.y) {
            this.y += this.speed
        }

        // 容错处理，防止人物鬼畜
        if (Math.abs(this.targetX - this.x) <= 0.1 && Math.abs(this.targetY - this.y) <= 0.1) {
            this.x = this.targetX
            this.y = this.targetY
        }
    }

    move(inputDirection: CONTROLLER_ENUM) {
        if (inputDirection === CONTROLLER_ENUM.TOP) {
            this.targetY -= 1
        } else if (inputDirection === CONTROLLER_ENUM.BOTTOM) {
            this.targetY += 1
        } else if (inputDirection === CONTROLLER_ENUM.LEFT) {
            this.targetX -= 1
        } else if (inputDirection === CONTROLLER_ENUM.RIGHT) {
            this.targetX += 1
        } else if (inputDirection === CONTROLLER_ENUM.TURN_LEFT) {
            this.fsm.setParams(PARAMS_NAME_ENUM.TURN_LEFT, true)
        }
    }
}

```

State.ts
```typescript
import ResourceManager from "../runtime/ResourceManager";
import PlayerStateMachine from "../script/player/PlayerStateMachine";

const SECOND_FRAMES = 8  // 每秒帧数
const ANIMATION_SPEED = 1 / SECOND_FRAMES

export default class State {
    private animationClip: cc.AnimationClip = null;
    constructor(
        private fsm: PlayerStateMachine,
        private path: string,
        private wrapMode: cc.WrapMode = cc.WrapMode.Normal) {
        this.init()
    }
    async init() {
        const promise = ResourceManager.Instance.loadPlist(this.path)
        this.fsm.waitingList.push(promise)
        const spriteFrames = await promise

        // 为animation组件添加动画剪辑，并设置动画的各个属性。
        // frames 这是一个 SpriteFrame 的数组； 每秒多少帧
        this.animationClip = cc.AnimationClip.createWithSpriteFrames(spriteFrames, SECOND_FRAMES);
        this.animationClip.name = this.path
        this.animationClip.duration = spriteFrames.length * ANIMATION_SPEED // 这个动画剪辑的周期
        this.animationClip.wrapMode = this.wrapMode;
    }
    // 执行动画
    run() {
        this.fsm.animationComponent.addClip(this.animationClip);
        this.fsm.animationComponent.play(this.path);
    }
}
```

## ✅ 使用动画事件 AnimationEvent 

当turn-left 动画执行完后，再回到idle动画，所有我们需要监听turn-left动画结束的回调：

<img width="781" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/d5d2a313-ec17-4204-aed8-dc14b9d95a57">

触发器类型：TRIGGER 类型。
触发器用于一次性的条件判断，当触发器完成了一次条件判断之后，应该把它设置为未出发状态，也就是把true，设置为false。
所以，执行完run方法之后，需要执行一个 resetTrigger 方法，将触发器状态设置false：

<img width="822" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/3d5e3904-f7e4-4590-a9fc-32799082c4fe">

至此，就实现了 turn-left动画后，又回到idle动画

## ✅ 提取抽象基类StateMachine

新建基类  StateMachine.ts , 然后拷贝 PlayerStateMachine的代码，修改，看哪些需要保留:

```typescript
// StateMachine.ts

const { ccclass, property } = cc._decorator;

type ParamsValueType = boolean | number

export interface IParamsValue {
    type: FSM_PARAMS_TYPE_ENUM,
    value: ParamsValueType
}
export const getInitParamsTrigger = () => {
    return {
        type: FSM_PARAMS_TYPE_ENUM.TRIGGER,
        value: false
    }
}

@ccclass
export abstract class StateMachine extends cc.Component {

    // 当前State
    private _currentState: State = null
    // 有限状态机 参数列表
    params: Map<string, IParamsValue> = new Map()
    // 状态机列表
    stateMachines: Map<string, State> = new Map()
    // 动画组件
    animationComponent: cc.Animation = null
    // Promise list
    waitingList: Array<Promise<cc.SpriteFrame[]>> = []

    getParams(paramName: string) {
        if (this.params.has(paramName)) {
            return this.params.get(paramName).value
        }
    }
    setParams(paramName: string, value: ParamsValueType) {
        if (this.params.has(paramName)) {
            this.params.get(paramName).value = value
            this.run()
            this.resetTrigger()
        }
    }

    // 重置触发器
    resetTrigger() {
        for (const [_, pValue] of this.params) {
            if (pValue.type === FSM_PARAMS_TYPE_ENUM.TRIGGER) {
                pValue.value = false
            }
        }
    }

    get currentState() {
        return this._currentState
    }
    set currentState(newState) {
        this._currentState = newState
        this.currentState.run()
    }
    // 交给每个子类去实现
    abstract init(): void
    abstract run(): void
}

```

让 PlayerStateMachine 继承自 StateMachine ：

```typescript

@ccclass
export class PlayerStateMachine extends StateMachine {

    async init() {
        // animation 组件
        this.animationComponent = this.addComponent(cc.Animation)
        // 初始化参数
        this.initParams()
        // 初始化状态机
        this.initStateMachine()
        // 监听动画
        this.initAnimationEvent()
        await Promise.all(this.waitingList)
    }
    initParams() {
        this.params.set(PARAMS_NAME_ENUM.IDEL, getInitParamsTrigger())
        this.params.set(PARAMS_NAME_ENUM.TURN_LEFT, getInitParamsTrigger())
    }
    initStateMachine() {
        this.stateMachines.set(PARAMS_NAME_ENUM.IDEL, new State(this, 'ui/player/idle/top/idle', cc.WrapMode.Loop))
        this.stateMachines.set(PARAMS_NAME_ENUM.TURN_LEFT, new State(this, 'ui/player/turnleft/top/turnleft', cc.WrapMode.Normal))
    }

    initAnimationEvent() {
        // 动画结束的回调
        this.animationComponent.on(cc.Animation.EventType.FINISHED, () => {
            const currentClip = this.animationComponent.currentClip
            if (!currentClip) {
                console.log("Current Clip is Null")
                return
            }
            const clipName = currentClip.name
            const whiteList = ['turn']
            if (whiteList.some(v => clipName.includes(v))) {
                this.setParams(PARAMS_NAME_ENUM.IDEL, true)
            }
        })
    }
    run() {
        switch (this.currentState) {
            case this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT):
            case this.stateMachines.get(PARAMS_NAME_ENUM.IDEL):
                if (this.params.get(PARAMS_NAME_ENUM.TURN_LEFT).value) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.TURN_LEFT)
                } else if (this.params.get(PARAMS_NAME_ENUM.IDEL).value) {
                    this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                }
                break;
            default:
                this.currentState = this.stateMachines.get(PARAMS_NAME_ENUM.IDEL)
                break;
        }
    }
}
```

接着，修改State中的fsm 为 StateMachine：

<img width="676" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/46be56ce-fe45-41c2-8bf5-b45a72ae64d2">

## ✅ 数据与UI分离，提取State和Direction 数据字段作为UI变更入口

数据、UI分离思想是什么？

即，我们的任何操作，都应该写改变我们的数据，再改变UI。

<img width="720" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/d22d265c-d470-4fec-bff9-be8195baa653">

对应到`PlayerManager`的`move`方法中，我们不应该直接执行 `fsm`的`setParams`方法，我们应该先改动数据，再通过数据驱动状态机去改边动画UI。

#### 怎么做那？

首先，给 `PlayerManager` 定义两个字段，分别代表当前人物的状态和方向，并给两个字段添加get和set：

```typescript
// 人物方向
private _direction: DIRECTION_ENUM
// 人物状态
private _state: ENTITY_STATE_ENUM
```

在执行move方法时，先改变state和direction，然后再驱动fsm的setParams 方法执行。

新增一个代表方向的参数枚举：

<img width="451" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/26ff3d15-af6d-4bd6-877c-29bf3252ea3a">

在initParams中初始化这个参数：

<img width="795" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c57af224-64d3-4647-9a25-c5bf3e598caa">

左转时也需要判断当前方向：
<img width="829" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/6c7c79d8-8b5b-4d6a-8e3f-f8207dbe5ded">

## ✅ 使用子状态机SubStateMachine 实现同状态不同方向的封装

当我们状态机的同一状态，不同方向的动画越来越多的时候，PlayStateMachine代码会越来越多，难以维护。

比如，turnleft左转状态：

* 人物面向top时，有左转状态
* 人物面向bottom时，有左转状态
* 人物面向left时，有左转状态
* 人物面向right时，有左转状态

再比如，idle状态：

* 人物面向top时，有idle状态
* 人物面向bottom时，有idle状态
* 人物面向left时，有idle状态
* 人物面向right时，有idle状态

再比如，turnright右转状态、attack 攻击状态... 都是同理的。

所以，我们提出一个新的概念，叫**子状态机**。

创建一个类：SubStateMachine.ts 

<img width="806" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/460078a5-9f32-4003-9ebe-aa0b01ae2121">

TurnLeftSubStateMachine

```typescript
const BASE_URL = 'ui/player/turnleft' 
export default class TurnLeftSubStateMachine extends SubStateMachine {
    constructor(fsm: StateMachine) {
        super(fsm)
        this.stateMachines.set(
            DIRECTION_ENUM.TOP,
            new State(fsm, `${BASE_URL}/top`)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.BOTTOM,
            new State(fsm, `${BASE_URL}/bottom`)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.LEFT,
            new State(fsm, `${BASE_URL}/left`)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.RIGHT,
            new State(fsm, `${BASE_URL}/right`)
        )

    }

    run(): void {
        // 根据方向参数来判断，当前子状态机应该使用哪个状态
        const value = this.fsm.getParams(PARAMS_NAME_ENUM.DIRECTION)
        this.currentState = this.stateMachines.get(DIRECTION_ORDER_ENUM[value as number])
    }
}
```

IdelSubStateMachine

```typescript
const BASE_URL = 'ui/player/idle'
export default class IdelSubStateMachine extends SubStateMachine {
    constructor(fsm: StateMachine) {
        super(fsm)
        this.stateMachines.set(
            DIRECTION_ENUM.TOP,
            new State(fsm, `${BASE_URL}/top`, cc.WrapMode.Loop)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.BOTTOM,
            new State(fsm, `${BASE_URL}/bottom`, cc.WrapMode.Loop)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.LEFT,
            new State(fsm, `${BASE_URL}/left`, cc.WrapMode.Loop)
        )

        this.stateMachines.set(
            DIRECTION_ENUM.RIGHT,
            new State(fsm, `${BASE_URL}/right`, cc.WrapMode.Loop)
        )

    }

    run(): void {
        // 根据方向参数来判断，当前子状态机应该使用哪个状态
        const value = this.fsm.getParams(PARAMS_NAME_ENUM.DIRECTION)
        this.currentState = this.stateMachines.get(DIRECTION_ORDER_ENUM[value as number])
    }
}
```

可以看出我们的子状态机中有些代码是完全重复的，下面会继续对子状态机进行一层抽象。

同样，也会对PlayerManager进行一层抽象，因为游戏中不仅有Player，还有敌人，他们有大量属性是一样的，所以会继续抽象一个`EntityManager` 来把一些公用的字段抽象出来。

## ✅ 抽取基类 EntityManager和DirectionSubStateMachine

EntityManager

```typescript

@ccclass
export default class EntityManager extends cc.Component {
    x: number = 0
    y: number = 0
    fsm: PlayerStateMachine
    // 人物方向
    private _direction: DIRECTION_ENUM
    // 人物状态
    private _state: ENTITY_STATE_ENUM

    get direction() {
        return this._direction
    }
    set direction(newDirection) {
        if (newDirection) {
            this._direction = newDirection
            this.fsm.setParams(PARAMS_NAME_ENUM.DIRECTION, DIRECTION_ORDER_ENUM[newDirection])
        }
    }

    get state() {
        return this._state
    }
    set state(newState) {
        if (newState) {
            this._state = newState
            this.fsm.setParams(this._state, true)
        }
    }

    async init(params: IEntity) {
        // 添加sprite组件
        const sprite = this.node.addComponent(cc.Sprite)
        sprite.sizeMode = cc.Sprite.SizeMode.CUSTOM
        sprite.node.setContentSize(TILE_WIDTH * 4, TILE_HEIGHT * 4)

        this.x = params.x
        this.y = params.y
        this.direction = params.direction //DIRECTION_ENUM.TOP
        this.state = params.state //ENTITY_STATE_ENUM.IDEL
    }

    update() {
        this.node.setPosition(this.x * TILE_WIDTH - TILE_WIDTH * 1.5, -this.y * TILE_HEIGHT + TILE_HEIGHT * 1.5)
    }
}
```

DirectionSubStateMachine

```typescript
export default class TurnLeftSubStateMachine extends SubStateMachine {
    run(): void {
        // 根据方向参数来判断，当前子状态机应该使用哪个状态
        const value = this.fsm.getParams(PARAMS_NAME_ENUM.DIRECTION)
        this.currentState = this.stateMachines.get(DIRECTION_ORDER_ENUM[value as number])
    }
}
```

让子状态机 IdelSubStateMachine 和 TurnleftSubStateMachine 都继承自 DirectionSubStateMachine。
让PlayerManager继承自  EntityManager

## ✅ 整体结构图

<img width="1424" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8bd8ac62-253a-45f5-b317-231b78ec3bef">

## ✅ 为TileManager 添加碰撞检测所需属性 moveable、turnable

<img width="705" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/e8053a7b-50f0-4f77-add5-70a07d101fa8">


增加type，然后根据type来设置moveable、turnable成员字段

<img width="940" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/e38030b6-0831-44d3-8f3a-ce7439c24688">

需要将type类型保存到`DataManager`里，这样PlayerManager在执行move方法时，才能根据每个瓦片的 moveable、turnable决定人物能不能走，能不能转。
所以在DataManager中新增一个字段：

```typescript
tileInfo: Array<Array<TileManager>>
```
接着，在TileMapManager中将数据存入 DataManager

<img width="1206" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/4177b923-f52f-4951-9a66-c5f2130f374b">

接着，我们就可以在PlayerManager的move方法里，拿到瓦片信息了： `DataManager.Instance.tileInfo`. 然后就可以根据moveable 和turnable字段来判断人物能不能走，能不能转

## ✅ 完成Player和TileMap的碰撞检测

```typescript

// 是否撞了
willBlock(inputDirection: CONTROLLER_ENUM): boolean {
        const { targetX, targetY, direction } = this
        const { tileInfo } = DataManager.Instance

        if (inputDirection === CONTROLLER_ENUM.TOP) {
            // 如果输入的 top,此时人物本身也是top
            if (direction === DIRECTION_ENUM.TOP) {
                const playerNextY = this.y - 1
                const weaponNextY = this.y - 2
                if (playerNextY < 0) {
                    return true
                }
                // 拿到人物的下一个瓦片
                const playerTile = tileInfo[this.x][playerNextY]
                const weaponTile = tileInfo[this.x][weaponNextY]
                if (playerTile && playerTile.moveable && (!weaponTile || weaponTile.turnable)) {

                } else {
                    return true
                }
            }
        } else if (inputDirection === CONTROLLER_ENUM.TURN_LEFT) {
            let nextX
            let nextY
            // 如果人物面向是朝上的话，需要的瓦片就是 y-1，x-1
            if (direction === DIRECTION_ENUM.TOP) {
                nextX = this.x - 1
                nextY = this.y - 1
            } else if (direction === DIRECTION_ENUM.BOTTOM) {
                nextX = this.x + 1
                nextY = this.y + 1
            } else if (direction === DIRECTION_ENUM.LEFT) {
                nextX = this.x - 1
                nextY = this.y + 1
            } else if (direction === DIRECTION_ENUM.RIGHT) {
                nextX = this.x + 1
                nextY = this.y - 1
            }

            // 接着判断3个瓦片是否 turnable，moveable
            if ((!tileInfo[this.x][nextY] || tileInfo[this.x][nextY].turnable) &&
                (!tileInfo[nextX][this.y] || tileInfo[nextX][this.y].turnable) &&
                (!tileInfo[nextX][nextY] || tileInfo[nextX][nextY].turnable)) {
                // empty
                console.log('empty')
            } else {
                return true
            }
        }
        return false
}
```

## ✅ 为Player碰撞添加动画效果

添加参数枚举 向前撞 BLOCK_FRONT：

<img width="493" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/83914859-982c-40a8-b8fe-f21f6f3c617d">

然后，在PlayerStateMachine 中注册参数：

<img width="826" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/20114eb5-f302-46f2-ab09-6ba729abea68">

然后，在PlayerStateMachine 中注册状态机：

<img width="689" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/bb18b386-9350-4c42-9ad7-61d631758356">

接着，修改PlayerStateMachine的run方法：


<img width="1160" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/17a90c91-5f40-46eb-8235-0fa46f51552d">

然后，回到PlayerManager，在willBlock 向前撞的时候，修改state：

<img width="1009" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/071dc768-e003-418e-abcb-f702356210de">

撞了之后，回到idle状态：

<img width="906" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/08e13a50-7b69-4467-89e1-066a198e5dae">


左转撞也同理：

* 新建 BlockFrontSubStateMachine
* 增加参数枚举 ： BLOCK_TURN_LEFT
* 增加ENTITY_STATE_ENUM 状态枚举 ： BLOCK_TURN_LEFT
* 回到PlayerStateMachine 注册参数，注册状态机, 在run方法增加case处理
* 回到 PlayerManager 在willBlock 左转撞的时候，修改state

## ✅ 实现敌人木骷髅WoodenSkeleton的渲染

创建 WoodenSkeletonManager
创建 WoodenSkeletonStateMachine 状态机

<img width="983" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/7ae144ed-40c8-497b-863d-55e4f7dff981">


创建 IdelSubStateMachine 子状态机
在BattleManager中增加 generateEnemies 方法

## ✅ 实现敌人WoodenSkeleton 木骷髅朝向Player的逻辑

Player出生的时候，就应该让敌人看着Player。 Player每走一步，敌人就应该判断一下Player当前在敌人的什么方位。然后根据Player所在的方位，来改变自己的朝向Direction。

首先，需要让Player移动结束时，触发一个事件。增加事件枚举： PLAYER_MOVE_END

接着，在PlayerManager中move方法中触发 PLAYER_MOVE_END
 
在 WoodenSkeletonManager 里监听 PLAYER_MOVE_END 事件，执行 onChangeDirection 方法：

<img width="906" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/d2fbb144-88b3-4e38-8904-a70e90ca87c4">


![image](https://github.com/kepuna/CocosGame/assets/9129983/3848a658-f566-4241-95df-9281434aefb7)

这里有一点需要注意，生成玩家和生成敌人的代码其实都是异步的：

<img width="880" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8122eac9-a10c-4586-b47d-12543d199682">

因为这两个方法内部都涉及到 `async init` 资源的异步加载。所以，玩家可能会比敌人生成的晚，所以在人物生成后，需要额外提醒敌人玩家已生成，敌人可以关注玩家了。

* 新增Event事件：PLAYER_BORN
* 在 generatePlayer方法中发送 PLAYER_BORN 事件
* 在 WoodenSkeletonManager 中监听 PLAYER_BORN 事件
* 接着，修改 BattleManager 中几个 generateXXX方法为 async

<img width="841" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/78ab2b2f-8d24-4d75-ac19-26bc2020d8b9">

这样，游戏启动后，玩家一生成完毕，敌人就收到事件，根据玩家的位置，改变自身朝向了：

<img width="367" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/badeb99c-cbad-4cee-b1f1-bc2a53fb2178">

## ✅ 完成木骷髅WoodenSkeleton 攻击逻辑以及动画

Player移动结束，看是否进入敌人的攻击范围，如果进入敌人攻击范围，敌人就会主动攻击

<img width="868" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/55729e14-9049-4873-8f32-9bdd9c042449">


接着，创建 AttackSubStateMachine 子状态机：

<img width="1120" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/405e1ee9-8aac-439c-b13d-837b8a01a4e2">

然后，去 WoodenSkeletonStateMachine 中添加参数ATTACK，注册子状态机 AttackSubStateMachine

<img width="927" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/71c63917-8f42-4f71-a4a1-a1c45d132cf0">

接着，改下 WoodenSkeletonStateMachine 中的run方法，加入 attack相关逻辑

<img width="1077" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/fb0d8f04-0457-4cfe-b6eb-485f9c7c5cd4">

攻击动画结束，回到idle状态，

<img width="891" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/750ecbe1-6a89-4b71-8686-ec9956db67e3">

## ✅ 完成Player死亡逻辑以及动画

敌人攻击的时候，需要通知玩家，玩家需要查看自己是否到达死亡状态。

* 定义事件枚举：ATTACK—PLAYER
* 在onAttack() 发送 ATTACK—PLAYER 事件
* 游戏中是有2中死法，一种空中死 AIRDEATH，一种地面死 DEATH，所以定义两种死亡状态
* 在PlayerManager中监听 ATTACK—PLAYER 事件，执行 onDead 方法

<img width="503" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/51218bfd-c3ab-4234-a50b-d5f0e2bb40d4">

* 接着，给玩家添加死亡动画，创建 DeathSubStateMachine.ts 子状态机:

<img width="968" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/1d4852ad-68fa-41af-b5d4-89ced2d1a110">

* 接着在 PlayerStateMachine 中注册参数，注册状态机：

<img width="1076" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/a121c94a-b019-4749-bc87-243510e60882">

* 在 PlayerStateMachine 中改下run方法，增加 DEATH相关case，更新currentState 状态：

<img width="988" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/1d90b284-8a13-43d8-8309-b195635046a1">

至此，人物收到攻击，就可以播放死亡动画了。

<img width="339" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5add7a2a-609a-4307-b175-cd9521f15d22">

这里，还有问题，人物死亡后，还可以移动，

<img width="1014" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/db53cf1c-6d25-4f1c-bb86-f5f3ec31dc8d">

<img width="1008" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/bcb1d7e6-417a-4c84-9627-e3d60e28daf1">

同样，敌人不能再攻击，已经死亡的玩家。

<img width="1033" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/79f2c5ad-1ef2-45fa-8e01-bd176332b803">

## ✅ 完成Player攻击逻辑以及动画

* 增加判断，判断玩家输入时，当前是否为 willAttack 攻击中

<img width="1005" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5f161443-2412-44dd-8df5-7b128351b172">

* 增加 willAttack 方法

* 新建 AttackSubStateMachine 子状态机
* 回到 PlayerStateMachine 中注册 ATTACK 参数，注册 AttackSubStateMachine 子状态机，然后在run方法中增加case，更新currentStat
* 攻击完回到idle状态

## ✅ 完成WoodenSkeleton 死亡逻辑以及动画

当玩家改变为ATTACK状态时，通知敌人切换为死亡状态，播放死亡动画

* 新增事件枚举 ： ATTACK_ENEMY 
* 在PlayerManager的 inputHandler方法中发送事件

<img width="988" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/9a853c78-3bb4-4344-a5fc-b7cf78d4a12d">

* 回到 WoodenSkeletonManager ，监听ATTACK_ENEMY事件,执行onDead方法

这里有个问题，因为我们游戏中有多个敌人，所以PlayerManager 的willAttack 方法不应该返回一个boolean值，应该返回敌人的一个`唯一标识`。 
在 EntityManager 中新建一个 唯一标识的字段，id:string ，如何生成这个唯一标识？

<img width="1223" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b9514070-bbd2-468f-ab49-1bd7555fc187">

只有攻击的敌人id，等于当前唯一标识id，才切换死亡状态

<img width="586" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5f5eaf6d-b5ca-4a7c-95b6-554b3ae9f5e9">

接着，增加敌人死亡动画：

* 新建敌人的死亡子状态机 DeathSubStateMachine
* 然后在 WoodenSkeletonStateMachine 中注册参数：DEATH，注册子状态机 DeathSubStateMachine, 
* 修改run方法增加 DEATH的case，更新currentState

<img width="331" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/34978324-c822-483c-9083-b81762fca7ce">

至此，玩家攻击敌人，敌人死亡动画就完成了。

增加过滤，不要让玩家再攻击死掉的敌人。

<img width="1136" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b069eb5a-d1cb-437b-9688-67d6f0dbadec">

<img width="827" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c2ae883a-dc26-498d-834f-153eefc7ebe7">

## ✅ 完成木门Door的渲染和开门逻辑

当杀掉所有的敌人，门就会打开，然后消失。

* 新建 DoorManager
* 新建 DoorStateMachine 状态机
* 新建的门的子状态机 IdelSubStateMachine 和 DeathSubStateMachine
* 注册参数，注册状态机
* 在BattleManager 生成门

<img width="1021" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/5a66198c-f2cb-477f-b0a7-c00644ca02cc">

在PlayerManager中触发open：

<img width="758" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/951ef113-89f6-42bd-9934-ee18d2700f4c">

在BattleManager 生成门

<img width="585" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c0fe6447-16ba-40cb-8f17-cf030ed85f66">


## ✅ 完成铁骷髅 Iron Skeleton 并提取基类 EnemyManager

* 新建 IronSkeletonManager.ts
* 新建 IronSkeletonStateMachine.ts 
* 新建基类 EnemyManager

铁骷髅只有2中状态：

<img width="870" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/ee047851-f953-4737-8acb-bfd55301e195">

<img width="856" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8d709272-b530-4a37-948a-ec0eb75cf11a">

## ✅ 30- 完成Player与骷髅、门的碰撞检测

继续扩展PlayerManager的 `willBlock` 方法。 对门和骷髅也进行碰撞检测：

<img width="832" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/0b251748-dedf-493e-abcd-c953a362edb7">

如果人站的地方，或者枪站的地方，有一个地方有门的话，人物就不能往前走：

<img width="1102" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/bc2eb71f-d7b4-4d9a-87f5-c2cc3a8fa7d0">


## ✅ 31- 完成地裂陷阱Burst 和 Player空中死动画

地裂陷阱，它有3种状态： idle状态；人物踩上去时它会变成attack状态；当人物移开它会变成死亡状态。

新建 BurstStateMachine

* initAnimationEvent 不需要
* Run方法不用改，三种状态

新建BurstManager.ts

增加玩家空中死的动画，增加空中死子状态机，注册参数，注册状态机，改下run方法增加case：

## ✅ 32- 完成SpikesOne陷阱 - 地刺陷阱渲染

地刺陷阱一共有4种： 1刺、2刺、3刺、4刺. 我们会把每一种刺当作一种子状态，具体每一个刺的当前点数，作为状态机的一个参数，我们根据这两个参数来决定当前的地刺播放什么动画。

* 创建 SpikesManager

<img width="771" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/99751327-0352-440a-89b9-1638054ceaca">

* 新增两个参数枚举类型，在状态机中注册参数时用到：

<img width="592" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/ef971118-e914-4a1e-8b7b-f37a660888f1">

更新参数值的时候，也会用到：

<img width="802" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/9e17c8e3-f3a4-4071-815f-927f0ca1a9bd">

* 初始化时的参数类型

<img width="435" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/e4f6f09b-7adb-43b8-b03c-ee5cbef2ffba">


* 地刺类型：

<img width="490" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c551090f-cc2e-46be-b155-c6d4b1c98430">

* 根据 地刺类型type 来决定totalCount
<img width="532" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/09562012-30b4-4545-bb3e-298e4beac7ec">



➡️ 新建 SpikesStateManchine

<img width="1009" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/2ab43261-04b3-4a40-9514-2c2ed6c2d25c">

<img width="1129" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c361a392-2259-4c38-9328-287452df813e">


新建子状态机 SpikesOneSubStateMachine

<img width="1096" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/936d9fee-2cc6-418b-bdf0-8bfe3da31fdf">

## ✅ 完成二三四地刺陷阱渲染

* 抽取地刺的子状态机基类：SpikesSubStateMachine

<img width="1093" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b48c529e-206f-4f9d-93ad-05c84023b9ca">

* 然后让 SpikesOneSubStateMachine 删除run方法， 继承 SpikesSubStateMachine，
* 创建SpikesTwoSubStateMachine.ts 二刺的子状态机，继承 SpikesSubStateMachine
* 创建三刺、四刺的子状态机，继承 SpikesSubStateMachine
* 回到 SpikesStateMachine，注册二刺、三刺、四刺的子状态机; 修改run 方法

<img width="999" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8e6c745d-60ef-49f8-8a65-6c20865bc545">

<img width="925" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/023576fc-f260-421c-b412-d0772b2b540e">

* 修改BattleManager中的 generateSpikes方法中 SPIKES_ONE为  SPIKES_TWO、SPIKES_THREE... 看测试效果

## ✅ 完成Spikes循环播放以及攻击Player效果

玩家移动时，地刺切换不同点数。
在SpikesManager中监听玩家的移动

## ✅ 通过Level文件动态生成所有Entity实体并实现通关逻辑

<img width="707" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/83012c7a-f84b-42a3-9922-87ed6c075d98">

<img width="1228" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/eede43f4-dc4c-4bc7-a6d2-0f076bbf3b29">

<img width="651" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/fd8fcd5a-2225-4ab8-b70e-06d2d98d9b77">

<img width="789" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/3554e799-a4cd-4992-921c-419f4d935fdc">

在 onLoad 添加测试，之后想看其他level的情况，直接修改levelIndex即可：

<img width="793" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/92f2c8ab-b891-4236-a30f-5ecc41c3e854">

检测玩家是否到达本关卡终点，切换下一关：


<img width="972" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c304ff01-b900-4c82-8448-60c00a1a72df">


## ✅ 完成移动生成烟雾


烟雾只有2种状态：1种渐隐状态，1种死亡状态

* 创建SmokeManager.ts 
* 创建 SmokeStateMachine.ts 
* 创建烟雾的两种子状态机：IdleSubStateMachine 和 DeathSubStateMachine
* 回到 SmokeStateMachine 中注册参数、注册状态机
* 监听idle状态动画结束，切换为death状态

<img width="959" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/bfc6ae33-3df0-40db-b02d-20b660b8c438">

* 因为是玩家移动时生成烟雾，所以要监听玩家的移动，回到PlayManager的move方法中，调用showSmoke方法

<img width="816" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/f39a71af-f192-4a09-873d-6149c0bf946c">

* 回到BattleManager 监听 SHOW_SMOKE 事件

```typescript
  EventManager.Instance.on(EVENT_ENUM.SHOW_SMOKE, this.generateSmoke, this)
```

<img width="1087" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8928a4af-9a9a-49c5-89f9-28c3978c979a">


这里需要注意一点，因为烟雾死亡是空状态，并没有图片，所以原来State中动画相关的逻辑需要修改下：

<img width="1140" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/65b5b0f5-7b1c-4163-bb31-0416e2833175">

这样烟雾才能切换到death死亡状态，不然烟雾会停留到idle状态的最后一帧，就会显示一个小白点。

## ✅ 完成DrawManager组件实现屏幕渐入渐出效果

创建一个DrawManager

添加Graphics组件

## ✅ 通过FaderManager单例统一管理渐入渐出效果

因为渐入渐出效果，是几个场景公用的，所以我们需要一个持久的节点在不同的场景中进行保存。
所以，这里会使用到脚本组件中，一个叫常驻组件的方法来实现常驻节点。

创建单例 FaderManager

<img width="692" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/fa626ded-2416-43aa-8d4e-eee6da407844">

在 BattleManager 中用 FaderManager：

<img width="884" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/a2a8f177-649c-41fe-9cd7-56980441753c">


## ✅ 使用Sin正弦函数实现震动效果Shake

创建脚本ShakeManager：

<img width="581" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/565d93f9-99a4-4c89-8e22-473a93f15401">

<img width="969" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c58aea57-17ed-41f7-a87a-a45657ea0caa">


给舞台添加 ShakeManager 脚本

<img width="717" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/ec818cb6-d08a-4f81-8548-0fcf17e6dee2">


我们需要一个让Shake停下来的方法，因为可能在adaptPos 你还在震动，显然不太好。

<img width="817" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c9499cfd-5842-41f7-8e78-642d8f93d493">

## ✅ 完善4个方向的震动

PlayerManager中willBlock时震动方向就不能写死了：

<img width="833" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/bec20adb-feea-4707-9886-859048eb02bb">

需要根据当前输入的方向是上，还是下，左，右来设置 willBlock 时震动的方向

<img width="1160" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/e5bf792c-364a-43cd-9c43-b22582b8a158">

## ✅ 补全Player攻击震动效果和地裂陷阱下坠震动效果

玩家攻击敌人的震动效果，因为不是发生在我们攻击的第一帧，所以我们需要使用动画的帧事件来实现。当动画执行到具体的某一帧才执行震动效果。


* 首先，需要封装一个事件的对象，然后把这个对象 push进 animationClip的events数组里
* 所以，在State的构造函数里，需要加一个参数来接收这个事件对象

<img width="827" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/066aed31-2a98-4055-8c62-1b2387a5a01a">

来到Player的 AttackSubStateMachine子状态机里, 重新更新 new State（）的逻辑：

<img width="977" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/a0638fdc-0c59-469c-bbac-aef218723623">

回到PlayerManager中增加 onAttackShake 方法：

<img width="726" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/0d8b551f-36a8-400e-9368-1af16c01b115">

➡️ 地裂陷阱的震动

到BurstManager 中，当地裂切换到死亡状态时，震动一下：

<img width="1014" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c65715ed-6b98-4dde-baa5-cd06a3af0494">


## ✅ 42- 撤回功能，完成Record和Revoke函数

撤回功能很简单。我们在移动或者是攻击时，把场景中所有实体Entity的x、y、state、direction 等信息都保存成一个数据，存到DataManager中。

当玩家按 Undo按钮时，我们再把数据重新赋值给场景中的实体，这样就实现撤回了。

首先，来到DataManager，需要一个保存数据的数组：`records: IRecord[]`

然后，回到BattleManager，新增 record方法和revoke方法

<img width="877" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/2d3dc750-cdab-4266-8211-e472c88005d7">

<img width="995" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/0cdd8883-9323-4b4f-953b-2a880067acab">

## ✅ 43- 撤销功能，使用保存的数据实现数据和UI的还原

增加2个事件枚举：

<img width="669" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b719989b-f022-4770-b579-99ac6e3d0d31">

回到BatterManager 注册事件监听：

<img width="909" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/7659f88b-cc47-4ea3-935f-9ce01d95c71d">

接着，来到PlayerManager中触发事件：

<img width="606" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/b6c1476a-51b4-47a5-966d-ff872108babc">

<img width="732" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c9853dba-7cfb-4c74-8c5d-e6ee3940cdfc">

接着，创建Menu节点，制作顶部三个按钮, 并创建MenuManager：

<img width="295" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/665069a1-25bd-4dbb-890c-6300ce9866d2">

<img width="695" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/50d1e340-27e2-43c1-b75c-c280535f2ddb">

接着，在BattleManager中监听 RESTART_LEVEL，QUIT_BATTLE，REVOKE_STEP 等事件

## ✅ 完成Start场景、Battle场景Menu UI和过渡效果

* 新建Start Scene， 布局UI
* 创建StartManager

<img width="759" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c9f7b3e5-c623-4293-a890-7fbee54e4b33">

* 避免Start场景切换到Battle场景时会闪一下，我们在Battle中增加一个字段标识 ： inited：boolean

<img width="876" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/ccf4cc5d-6fea-4b88-b19a-c86178b0907b">


## ✅ 完成Loading资源加载场景




