
首先，拖入素材，搭建好UI

<img width="1018" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/88fd2f01-ba18-4627-beaa-8167cd4d7d14">

* 点击攻击的时候，我消耗一个ap（action point）点数，敌人的hp进行扣除，我们的ap点数用完后，敌人就会攻击我们

<img width="856" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/73d1047b-fb12-4824-8a58-1fc5e02330ef">

<img width="832" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/069340af-d9c2-4d88-9048-7b1315a6c635">

给attackBtn节点添加Button组件，目的是要增加点击事件和按钮点击效果：

<img width="471" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/40321ffc-b231-4474-8684-967b0f11030c">

敌人受到攻击时，让它有个动画效果，给敌人添加动画效果：

初始位置不同，移动到第二帧、第三帧的位置，改变一下敌人的位置
<img width="616" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/27f89d11-cd9a-45b5-9347-9d4cbae67ecf">

并且可以给敌人增加一个刀光的动画效果：
<img width="631" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/8b8928d2-4c2e-4213-b940-01c8fe71b3b8">


修改Label的overflow方式，可以根据文字长度适应，修改Label宽高为（60，100）
<img width="477" alt="image" src="https://github.com/kepuna/CocosGame/assets/9129983/c08568e1-5efb-4d63-bbc1-7ce88c8ed772">




