下文只是列出所有可用的方法，你在创建任务时在不需要修改对应内容的时候不需要使用对应的方法，因为创建任务时会自动填充默认值。

```javascript
// 方法一：使用setChapterId设置上下文，然后使用单参数方法
QuestApi.quest(context => {
    // 设置上下文的章节ID
    context.setChapterId("chapter_id");
    
    // 创建任务 - 使用单参数方法
    context.quest("quest_id")
        .withTitle("任务标题")
        .withDescription("任务描述")
        .withPosition(100, 100) // 设置任务在GUI中的位置
        .withSubtitle("子标题")
        .withOptional(false) // 是否为可选任务
        .withHideDetailsUntilStartable(Tristate.DEFAULT) // 隐藏详情直到可开始
        .withHideUntilComplete(Tristate.DEFAULT) // 直到完成前隐藏
        .withHideText(Tristate.DEFAULT) // 隐藏文本
        .withCustomClickAction(false) // 自定义点击动作
        .withCustomClick("") // 自定义点击命令
        .withDisableToast(false) // 禁用完成提示
        .withDisableJEI(Tristate.DEFAULT) // 禁用JEI集成
        .withShape("default") // 任务形状
        .withSize(1.0) // 任务大小
        .withMinRequiredDependencies(0) // 最小依赖数
        .withIgnoreRewardBlocking(false) // 忽略奖励阻塞
        .withIcon(ItemStack.of("minecraft:diamond")) // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});

// 方法二：直接使用双参数方法
QuestApi.quest(context => {
    // 创建任务 - 使用双参数方法，无需预先设置章节ID
    context.quest("quest_id", "chapter_id")
        .withTitle("任务标题")
        .withDescription("任务描述")
        .withPosition(100, 100)
        .withIcon("minecraft:diamond");
});

// 方法三：混合使用（不推荐，容易混淆）
QuestApi.quest(context => {
    // 设置上下文的章节ID
    context.setChapterId("chapter_id");
    
    // 使用双参数方法，会覆盖上下文中的章节ID
    context.quest("quest_id", "another_chapter_id")
        .withTitle("任务标题")
        .withDescription("任务描述")
        .withPosition(0, 0)
        .withIcon("minecraft:diamond");
});
```