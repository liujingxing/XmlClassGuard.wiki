# 更新日志

 ## **v1.0.1**

 ### 2022-04-05

- 新增`findConstraintReferencedIds`任务，该任务需要配置`AabResGuard`插件使用，可将约束布局`constraint_referenced_ids`属性的值，自动添加进`AabResGuard`的白名单中

- 兼容 `gradle 7.0` 以下版本

- 类混淆后，加强文本替换逻辑，以降低误杀率


 ## **v1.0.0**

 ### 2022-03-27

- XmlClassGuard一个可混淆任意类的`gradle`插件，上架Google Paly的杀手锏利器