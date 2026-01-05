章节组不存在父项目，所以只有单参数方法。

```javascript
// 使用QuestApi.chapterGroup()方法创建章节组
QuestApi.chapterGroup(context => {
    // 创建章节组
    context.chapterGroup("chapter_group_id")
        .withTitle("章节组标题")
        .withDescription("章节组描述")
        .withIcon(ItemStack.of("minecraft:bookshelf")) // 设置图标
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```