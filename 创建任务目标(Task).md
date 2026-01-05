目前支持除了**观察任务**以外的所有任务目标

#### 方法一：使用setQuestId设置上下文，然后使用单参数方法

```javascript
// 设置上下文
QuestApi.task(context => {
    // 设置任务所属的任务ID
    context.setQuestId("quest_id");
    
    // 创建物品任务目标 - 使用单参数方法
    context.itemTask("item_task_id")
        .withTitle("收集物品")
        .withItem(ItemStack.of("minecraft:diamond", 10)) // 需要收集的物品
        .withCount(10) // 需要的数量
        .withConsumeItems(Tristate.TRUE) // 是否消耗物品
        .withOnlyFromCrafting(Tristate.FALSE) // 是否仅来自合成
        .withMatchNBT(Tristate.FALSE) // 是否匹配NBT
        .withWeakNBTmatch(false) // 弱NBT匹配
        .withTaskScreenOnly(false) // 仅在任务屏幕显示
        .withIcon(ItemStack.of("minecraft:diamond")) // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

#### 方法二：直接使用双参数方法

```javascript
// 创建物品任务目标 - 使用双参数方法，无需预先设置任务ID
QuestApi.task(context => {
    context.itemTask("item_task_id", "quest_id")
        .withTitle("收集物品")
        .withItem(ItemStack.of("minecraft:diamond", 10))
        .withCount(10)
        .withConsumeItems(Tristate.TRUE)
        .withIcon(ItemStack.of("minecraft:diamond"))
        .withTags(["tag1", "tag2"])
        .disableToast(false);
});
```

### 5.1 物品任务目标 (ItemTask)

```javascript
QuestApi.task(context => {
    // 使用双参数方法创建物品任务目标
    context.itemTask("collect_diamonds", "quest_id")
        .withTitle("收集钻石")
        .withDescription("收集10个钻石")
        .withItem(ItemStack.of("minecraft:diamond")) // 需要收集的物品
        .withCount(10) // 需要的数量
        .withConsumeItems(Tristate.TRUE) // 是否消耗物品
        .withOnlyFromCrafting(Tristate.FALSE) // 是否仅来自合成
        .withMatchNBT(Tristate.FALSE) // 是否匹配NBT
        .withWeakNBTmatch(false) // 弱NBT匹配
        .withTaskScreenOnly(false) // 仅在任务屏幕显示
        .withIcon(ItemStack.of("minecraft:diamond")) // 设置图标
        .withTags(["collection", "mining"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.2 经验任务目标 (XPTask)

```javascript
QuestApi.task(context => {
    // 创建经验任务目标
    context.xpTask("gain_experience", "quest_id")
        .withTitle("获得经验")
        .withDescription("获得100点经验值")
        .withValue(100) // 需要的经验值
        .withIcon(ItemStack.of("minecraft:experience_bottle")) // 设置图标
        .withTags(["progression", "experience"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.3 击杀任务目标 (KillTask)

```javascript
QuestApi.task(context => {
    // 创建击杀任务目标
    context.killTask("kill_zombies", "quest_id")
        .withTitle("击杀僵尸")
        .withDescription("击杀10只僵尸")
        .withEntity("minecraft:zombie") // 需要击杀的生物
        .withValue(10) // 需要击杀的数量
        .withIcon(ItemStack.of("minecraft:zombie_spawn_egg")) // 设置图标
        .withTags(["combat", "zombie"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.4 自定义任务目标 (CustomTask)

```javascript
QuestApi.task(context => {
    // 创建自定义任务目标
    context.customTask("custom_quest", "quest_id")
        .withTitle("自定义任务")
        .withDescription("通过自定义逻辑完成的任务")
        .withIcon(ItemStack.of("minecraft:command_block")) // 设置图标
        .withTags(["custom", "scripted"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.5 进度任务目标 (AdvancementTask)

```javascript
QuestApi.task(context => {
    // 创建进度任务目标
    context.advancementTask("get_diamond_advancement", "quest_id")
        .withTitle("获得钻石进度")
        .withDescription("达成"获得钻石"进度")
        .withAdvancement("minecraft:story/mine_diamond") // 需要达成的进度
        .withIcon(ItemStack.of("minecraft:diamond")) // 设置图标
        .withTags(["progression", "advancement"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.6 维度任务目标 (DimensionTask)

```javascript
QuestApi.task(context => {
    // 创建维度任务目标
    context.dimensionTask("visit_nether", "quest_id")
        .withTitle("前往下界")
        .withDescription("进入下界维度")
        .withDimension("minecraft:nether") // 需要前往的维度
        .withIcon(ItemStack.of("minecraft:nether_portal")) // 设置图标
        .withTags(["exploration", "dimension"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.7 生物群系任务 (BiomeTask)

```javascript
QuestApi.task(context => {
    // 创建生物群系任务目标
    context.biomeTask("explore_desert", "quest_id")
        .withTitle("探索沙漠")
        .withDescription("进入沙漠生物群系")
        .withBiome("minecraft:desert") // 需要探索的生物群系
        .withIcon(ItemStack.of("minecraft:sand")) // 设置图标
        .withTags(["exploration", "biome"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.8 勾选任务 (CheckmarkTask)

```javascript
QuestApi.task(context => {
    // 创建勾选任务目标
    context.checkmarkTask("manual_check", "quest_id")
        .withTitle("手动确认")
        .withDescription("手动勾选以完成任务")
        .withIcon(ItemStack.of("minecraft:paper")) // 设置图标
        .withTags(["manual", "check"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.9 能量任务目标 (EnergyTask)

```javascript
QuestApi.task(context => {
    // 创建能量任务目标
    context.energyTask("store_energy", "quest_id")
        .withTitle("存储能量")
        .withDescription("在设备中存储1000单位能量")
        .withValue(1000) // 需要的能量值
        .withIcon(ItemStack.of("minecraft:redstone")) // 设置图标
        .withTags(["tech", "energy"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```
### 5.9 Forge能量任务目标 (ForgeEnergyTask)

在Forge端请使用Forge能量任务，而不是能量任务。

```javascript
QuestApi.task(context => {
    // 创建能量任务目标
    context.forgeEnergyTask("store_energy", "quest_id")
        .withTitle("存储能量")
        .withDescription("在设备中存储1000单位能量")
        .withValue(1000) // 需要的能量值
        .withIcon(ItemStack.of("minecraft:redstone")) // 设置图标
        .withTags(["tech", "energy"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.10 流体任务目标 (FluidTask)

```javascript
QuestApi.task(context => {
    // 创建流体任务目标
    context.fluidTask("collect_water", "quest_id")
        .withTitle("收集水")
        .withDescription("收集1000mb水")
        .withFluid("minecraft:water") // 需要的流体
        .withValue(1000) // 需要的流体量
        .withIcon(ItemStack.of("minecraft:water_bucket")) // 设置图标
        .withTags(["fluid", "collection"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.11 位置任务目标 (LocationTask)

```javascript
QuestApi.task(context => {
    // 创建位置任务目标
    context.locationTask("reach_location", "quest_id")
        .withTitle("到达指定位置")
        .withDescription("到达坐标(100, 64, 100)附近10格范围内")
        .withDimension("minecraft:overworld") // 维度
        .withX(100) // X坐标
        .withY(64) // Y坐标
        .withZ(100) // Z坐标
        .withRadius(10) // 半径
        .withIcon(ItemStack.of("minecraft:map")) // 设置图标
        .withTags(["exploration", "location"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.12 阶段任务目标 (StageTask)

```javascript
QuestApi.task(context => {
    // 创建阶段任务目标
    context.stageTask("reach_stage", "quest_id")
        .withTitle("达成阶段")
        .withDescription("达成特定游戏阶段")
        .withStage("game_stage_name") // 需要的阶段
        .withIcon(ItemStack.of("minecraft:book")) // 设置图标
        .withTags(["progression", "stage"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.13 统计任务目标 (StatTask)

```javascript
QuestApi.task(context => {
    // 创建统计任务目标
    context.statTask("play_time", "quest_id")
        .withTitle("游戏时间")
        .withDescription("游戏时间达到1000分钟")
        .withStat("minecraft:custom:minecraft:play_one_minute") // 需要的统计
        .withValue(60000) // 需要的统计值（游戏时间以tick为单位）
        .withIcon(ItemStack.of("minecraft:clock")) // 设置图标
        .withTags(["statistic", "time"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.14 结构任务目标 (StructureTask)

```javascript
QuestApi.task(context => {
    // 创建结构任务目标
    context.structureTask("find_village", "quest_id")
        .withTitle("找到村庄")
        .withDescription("找到一个村庄")
        .withStructure("minecraft:village") // 需要探索的结构
        .withIcon(ItemStack.of("minecraft:map")) // 设置图标
        .withTags(["exploration", "structure"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 5.15 多种任务混合使用示例

```javascript
QuestApi.task(context => {
    // 为同一个任务创建多个不同类型的子任务
    context.itemTask("collect_wood", "quest_id")
        .withTitle("收集木头")
        .withItem(ItemStack.of("minecraft:oak_log"))
        .withCount(10)
        .withIcon(ItemStack.of("minecraft:oak_log"));
        
    context.xpTask("gain_xp", "quest_id")
        .withTitle("获得经验")
        .withValue(50)
        .withIcon(ItemStack.of("minecraft:experience_bottle"));
        
    context.killTask("kill_mob", "quest_id")
        .withTitle("击杀生物")
        .withEntity("minecraft:zombie")
        .withValue(5)
        .withIcon(ItemStack.of("minecraft:zombie_spawn_egg"));
        
    context.checkmarkTask("manual_check", "quest_id")
        .withTitle("手动确认")
        .withIcon(ItemStack.of("minecraft:paper"));
});
```
