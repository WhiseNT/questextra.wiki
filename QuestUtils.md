# QuestUtils使用指南

***
QuestUtils提供了不少实用工具来对FTB Quest进行修改。

## 获取FTB任务文件
```javascript
QuestUtils.getServerQuestFile()
```

## 生成long ID
```javascript
QuestUtils.genId("test")
```
通过输入string来生成对应的string格式的long ID（因为javascript无法直接输入long类型的数字）

## 解析long ID
```javascript
QuestUtils.parseId("test")
```
将string解析为long ID，如果string不是string格式的long则会调用一次genId方法来生成string格式的long再进行转换。

## 获取章节组
```javascript
QuestUtils.getChapterGroup("0000414122")
```
通过string格式的long ID来获取章节组对象

## 获取章节
```javascript
QuestUtils.getChapter("0000414122")
```
通过string格式的long ID来获取章节对象

## 获取任务
```javascript
QuestUtils.getQuest("0000414122")
```
通过string格式的long ID来获取任务对象

## 获取任务链接
```javascript
QuestUtils.getQuestLink("0000414122")
```
通过string格式的long ID来获取任务链接对象

## 获取奖励表
```javascript
QuestUtils.getRewardTable("0000414122")
```
通过string格式的long ID来获取奖励表对象

## 获取奖励
```javascript
QuestUtils.getReward("0000414122")
```
通过string格式的long ID来获取奖励对象

## 获取目标
```javascript
QuestUtils.getTask("0000414122")
```
通过string格式的long ID来获取目标对象

## 检查langkey
```javascript
QuestUtils.isLangKey("abcs")
```
返回boolean，用于判定string是否是lang key。

