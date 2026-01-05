#### 方法一：使用setQuestId设置上下文，然后使用单参数方法

```javascript
// 设置上下文
QuestApi.rewards(context => {
    // 设置奖励所属的任务ID
    context.setQuestId("quest_id");
    
    // 创建物品奖励 - 使用单参数方法
    context.itemReward("item_reward_id")
        .withTitle("物品奖励")
        .withItem("minecraft:diamond") // 奖励的物品
        .withCount(5) // 奖励数量
        .withRandomBonus(2) // 随机奖励数量
        .withOnlyOne(false) // 只能获得一次
        .withIcon("minecraft:diamond") // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

#### 方法二：直接使用双参数方法

```javascript
// 创建物品奖励 - 使用双参数方法，无需预先设置任务ID
QuestApi.rewards(context => {
    context.itemReward("item_reward_id", "quest_id")
        .withTitle("物品奖励")
        .withItem("minecraft:diamond")
        .withCount(5)
        .withRandomBonus(2)
        .withOnlyOne(false)
        .withIcon("minecraft:diamond")
        .withTags(["tag1", "tag2"])
        .disableToast(false);
});
```

### 6.1 物品奖励 (ItemReward)

```javascript
QuestApi.rewards(context => {
    // 使用双参数方法创建物品奖励
    context.itemReward("diamond_reward", "quest_id")
        .withTitle("钻石奖励")
        .withDescription("获得5个钻石")
        .withItem("minecraft:diamond") // 奖励的物品
        .withCount(5) // 奖励数量
        .withRandomBonus(2) // 随机奖励数量
        .withOnlyOne(false) // 只能获得一次
        .withIcon("minecraft:diamond") // 设置图标
        .withTags(["reward", "item"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.2 进度奖励 (AdvancementReward)

```javascript
QuestApi.rewards(context => {
    // 创建进度奖励
    context.advancementReward("nether_advancement", "quest_id")
        .withTitle("下界进度")
        .withDescription("获得进入下界的进度")
        .withAdvancement("minecraft:story/enter_the_nether") // 奖励的进度
        .withIcon("minecraft:nether_portal") // 设置图标
        .withTags(["reward", "advancement"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.3 经验奖励 (XPReward)

```javascript
QuestApi.rewards(context => {
    // 创建经验奖励
    context.xpReward("experience_reward", "quest_id")
        .withTitle("经验奖励")
        .withDescription("获得100点经验值")
        .withValue(100) // 奖励的经验值
        .withIcon("minecraft:experience_bottle") // 设置图标
        .withTags(["reward", "experience"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.4 命令奖励 (CommandReward)

```javascript
QuestApi.rewards(context => {
    // 创建命令奖励
    context.commandReward("command_reward", "quest_id")
        .withTitle("命令奖励")
        .withDescription("执行自定义命令")
        .withCommand("say 恭喜完成任务!") // 要执行的命令
        .withIcon("minecraft:command_block") // 设置图标
        .withTags(["reward", "command"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.5 选择奖励 (ChoiceReward)

```javascript
QuestApi.rewards(context => {
    // 创建选择奖励
    context.choiceReward("choice_reward", "quest_id")
        .withTitle("选择奖励")
        .withDescription("从多个选项中选择一个奖励")
        .withIcon("minecraft:chest") // 设置图标
        .withTags(["reward", "choice"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.6 随机奖励 (RandomReward)

```javascript
QuestApi.rewards(context => {
    // 创建随机奖励
    context.randomReward("random_reward", "quest_id")
        .withTitle("随机奖励")
        .withDescription("随机获得一个奖励")
        .withIcon("minecraft:ender_chest") // 设置图标
        .withTags(["reward", "random"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.7 自定义奖励 (CustomReward)

```javascript
QuestApi.rewards(context => {
    // 创建自定义奖励
    context.customReward("custom_reward", "quest_id")
        .withTitle("自定义奖励")
        .withDescription("通过自定义逻辑实现的奖励")
        .withIcon("minecraft:command_block") // 设置图标
        .withTags(["reward", "custom"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.8 阶段奖励 (StageReward)

```javascript
QuestApi.rewards(context => {
    // 创建阶段奖励
    context.stageReward("stage_reward", "quest_id")
        .withTitle("阶段奖励")
        .withDescription("获得特定游戏阶段")
        .withStage("game_stage_name") // 奖励的阶段
        .withIcon("minecraft:book") // 设置图标
        .withTags(["reward", "stage"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.9 任务奖励 (QuestReward)

```javascript
QuestApi.rewards(context => {
    // 创建任务奖励
    context.questReward("quest_reward", "quest_id")
        .withTitle("任务奖励")
        .withDescription("自动完成另一个任务")
        .withQuest("another_quest_id") // 要完成的任务ID
        .withIcon("minecraft:book") // 设置图标
        .withTags(["reward", "quest"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.10 表格奖励 (TableReward)

```javascript
QuestApi.rewards(context => {
    // 创建表格奖励
    context.tableReward("table_reward", "quest_id")
        .withTitle("表格奖励")
        .withDescription("从奖励表中获取奖励")
        .withTable("reward_table_id") // 奖励表ID
        .withIcon("minecraft:chest") // 设置图标
        .withTags(["reward", "table"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.11 标记奖励 (ToastReward)

```javascript
QuestApi.rewards(context => {
    // 创建标记奖励
    context.toastReward("toast_reward", "quest_id")
        .withTitle("标记奖励")
        .withDescription("显示一个标记消息")
        .withMessage("恭喜完成任务!") // 显示的消息
        .withIcon("minecraft:paper") // 设置图标
        .withTags(["reward", "toast"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```

### 6.12 多种奖励混合使用示例

```javascript
QuestApi.rewards(context => {
    // 为同一个任务创建多个不同类型的奖励
    context.itemReward("diamonds", "quest_id")
        .withTitle("钻石奖励")
        .withItem("minecraft:diamond")
        .withCount(5)
        .withIcon("minecraft:diamond");
        
    context.xpReward("experience", "quest_id")
        .withTitle("经验奖励")
        .withValue(100)
        .withIcon("minecraft:experience_bottle");
        
    context.commandReward("command", "quest_id")
        .withTitle("命令奖励")
        .withCommand("say 恭喜完成任务!")
        .withIcon("minecraft:command_block");
        
    context.toastReward("toast", "quest_id")
        .withTitle("标记奖励")
        .withMessage("恭喜完成任务!")
        .withIcon("minecraft:paper");
});
```
