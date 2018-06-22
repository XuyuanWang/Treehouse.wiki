## 注释

#### 1. 单行注释
* ###### 双斜线与右侧的注释内容之间保留一个空格
```Java
// good comment

//  bad comment

//bad comment
```

#### 2. 文档注释
* ###### 标准的文档注释写法为 /** ... */，一定要避免将其与多行注释混淆
```Java
/**
 * good comment
 */

/*
 * bad comment
 */
```
* ###### 方法描述与参数说明之间保留一个空行
```Java
/**
 * good comment
 *
 * @param id
 * @return
 */

/**
 *bad comment
 * @param id
 * @return
 */
```