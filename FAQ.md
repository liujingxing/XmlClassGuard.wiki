### 1、`findAabConstraintReferencedIds`、`findAndConstraintReferencedIds `、`moveDir`、`packageChange`及`xmlClassGuard`的作用域是哪些？

以上5个任务都会作用于整个项目，前提是**主module**得直接或间接依赖**子module**，与主module不相关的module，是不会有任何效果的

### 2、能混淆`aar`、`jar`及任意第三方库吗？

不能，`XmlClassGuard`的所有任务仅会作用于本地代码；当然，如果你有源码，集成到项目中，并让主module直接或间接依赖它，也是可以的

### 3、必须要配合`AabResGuard`使用吗？

非必须，当然如果你将`findConstraintReferencedIds`属性置为`true`，那就需要你手动集成[AabResGuard](https://github.com/bytedance/AabResGuard)

### 4、`xmlClassGuard`任务都会混淆哪些类？

`xmlClassGuard`任务会检索`res/layout`、`res/navigation`下的所有xml文件以及`AndroidManifest.xml文件`

- `res/layout`中，会检索`自定义View类`以及`自定义RecyclerView.LayoutManager类`

- `res/navigation`中，会检索`自定义fragment`类

- `AndroidManifest.xml`中，会检索`Application`类及`四大组件`


以上检索到的所有类，都会混淆其`包名+类名`；当然，除过以上这些类，还有一些类会被混淆，就是和以上这些类在同一包下的类，也会被混淆，

例如：`com.example.activity.HomeActivity`、`com.example.activity.User`, `User`类并不会在xml文件中检索到，理论上是不会被混淆的，但由于其跟`HomeActivity`类在同一包下，而`HomeActivity`会在xml中会被检索到，故会一起被混淆

### 5、如果保持某些类不被混淆？

首先，只要在`xml`文件中检索到的类，都会被混淆，这个无法保持；如果与`xml`无关的类也被混淆了，而你又不想将其混淆，只需要将该类换个目录即可


### 6、集成`XmlClassGuard`，命令栏里看不到相关任务

首先，取消勾选`Do not build Gradle task list during Gradle sync`，随后同步项目即可，如下

<img width="985" alt="image" src="https://user-images.githubusercontent.com/7237396/188532784-a14b08a5-01f0-4e5a-bf53-14c51e434d8b.png">

<img width="484" alt="image" src="https://user-images.githubusercontent.com/7237396/188532720-2b42ef66-91e4-40a3-846f-c47dec357495.png">



