
```javascript
// 方法一：使用setChapterId设置上下文，然后使用单参数方法
QuestApi.questLink(context => {
    // 设置上下文的章节ID
    context.setChapterId("chapter_id");
    
    // 创建任务链接 - 使用单参数方法
    context.questLink("quest_link_id")
        .withTitle("任务链接标题")
        .withDescription("任务链接描述")
        .withIcon(ItemStack.of("minecraft:paper")) // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});

// 方法二：直接使用双参数方法
QuestApi.questLink(context => {
    // 创建任务链接 - 使用双参数方法，无需预先设置章节ID
    context.questLink("quest_link_id", "chapter_id")
        .withTitle("任务链接标题")
        .withDescription("任务链接描述")
        .withIcon(ItemStack.of("minecraft:paper"))
        .withTags(["tag1", "tag2"])
        .disableToast(false);
});
```