## 注释
#### 1. 单行注释
* ###### 注释内容与左侧的双斜线之间保留一个空格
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
* ###### 方法描述与左侧的 * 号之间保留一个空格，与参数说明之间保留一个空行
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

## Java
#### 1. 秉持最小原则，为每一个方法设置合适的访问权限
* ###### 例如：仅在本类中使用的方法，一定置为私有

#### 2. 数组与集合的命名统一使用标准的名词复数，不必用特定后缀去标明其类型
```Java
// good
Student[] students;

// bad
Student[] studentArr;

// good
List<Student> students;

// bad
List<Student> studentList;
```