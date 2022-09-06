### 1、`findConstraintReferencedIds`、`moveDir`、`packageChange`及`xmlClassGuard`的作用域是哪些？

以上4个任务都会作用于整个项目，前提是**主module**得直接或间接依赖**子module**，与主module不相关的module，是不会有任何效果的

### 2、能混淆`aar`、`jar`及任意第三方库吗？

不能，`XmlClassGuard`的所有任务仅会作用于本地代码；当然，如果你有源码，集成到项目中，并让主module直接或间接依赖它，也是可以的

### 3、必须要配合`AabResGuard`使用吗？

非必须，当然如果你将`findConstraintReferencedIds`属性置为`true`，那就需要你手动集成[AabResGuard](https://github.com/bytedance/AabResGuard)

### 4、集成`XmlClassGuard`，命令栏里看不到相关任务

首先，取消勾选`Do not build Gradle task list during Gradle sync`，随后同步项目即可，如下

<img width="985" alt="image" src="https://user-images.githubusercontent.com/7237396/188532784-a14b08a5-01f0-4e5a-bf53-14c51e434d8b.png">

<img width="484" alt="image" src="https://user-images.githubusercontent.com/7237396/188532720-2b42ef66-91e4-40a3-846f-c47dec357495.png">



