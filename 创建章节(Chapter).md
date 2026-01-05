章节可以没有 章节组，所以你可以在没有设置上下文的时候使用单参数方法。
```javascript
// 方法一：使用setChapterGroupId设置上下文，然后使用单参数方法
QuestApi.chapter(context => {
    // 设置上下文的章节组ID
    context.setChapterGroupId("chapter_group_id");
    
    // 创建章节 - 使用单参数方法
    context.chapter("chapter_id")
        .withTitle("章节标题")
        .withDescription("章节描述")
        .withIcon(ItemStack.of("minecraft:book")) // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});

// 方法二：直接使用双参数方法
QuestApi.chapter(context => {
    // 创建章节 - 使用双参数方法，无需预先设置章节组ID
    context.chapter("chapter_id", "chapter_group_id")
        .withTitle("章节标题")
        .withDescription("章节描述")
        .withIcon(ItemStack.of("minecraft:book"))
        .withTags(["tag1", "tag2"])
        .disableToast(false);
    // 不属于任何章节组的任务创建
    context.chapter("chapter_id_2")
        .withTitle("章节标题")
});
```
