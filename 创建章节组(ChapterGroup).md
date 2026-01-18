章节组不存在父项目，所以只有单参数方法。

**如果遇到生成章节没有正确进入章节组时请重进存档。**

```javascript
// 使用QuestApi.chapterGroup()方法创建章节组
QuestApi.chapterGroup(context => {
    // 创建章节组
    context.chapterGroup("chapter_group_id")
        .withTitle("章节组标题")
        .withTags(["tag1", "tag2"]) // 设置标签
        .disableToast(false); // 禁用提示
});
```