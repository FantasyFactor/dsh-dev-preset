# 编码规范与约束-Node.js、JavaScript/TypeScript

## 命名规范

- 类名使用大写开头的驼峰命名（PascalCase）：GameObject、UserService
- 函数、方法、变量、参数使用小写开头的驼峰命名（camelCase）：bundleInfo、getUserInfo
- 私有字段使用前缀下划线：_tempPath（TypeScript 中可用 `private` 关键字）
- 常量使用全大写+下划线分割：ROOT_PATH、MAX_RETRY_COUNT（仅用于真正不可变的值）
- 布尔变量使用 is/has/can 前缀：isLoaded、hasPermission
- 事件名、回调使用 on 前缀：onComplete、onError
- 枚举使用大写开头的驼峰命名：AssetType
- 文件名使用 kebab-case（连字符）：user-service.js、asset-loader.ts
- 遇到缩写名词全大写或全小写：getMD5、md5
- 禁止使用意义不明、不常用的缩写：config > cfg
- 命名一定简洁表述作用或者特征，禁止超过5个单词，禁用使用长单词。

## 代码结构规范

- 使用 2 空格缩进（社区标准）
- 大括号使用 K&R 风格：左大括号跟在声明同一行
- 即使代码块只有单行，也要有大括号
- `;` 号后需要换行
- import/require 语句放在文件顶部
- 类内按静态字段、公开字段、构造方法、公开方法、私有方法的顺序排列

## 注释规范

- 使用 JSDoc 文档注释：`/** ... */`
- 类、函数、公开属性必须有 JSDoc 注释，自解释代码（如 `getName()`、`reset()`）除外
- 每个公开函数的参数必须有 `@param` 注释
- 有返回值的函数必须有 `@returns` 注释
- 方法内使用 `//` 单行注释，如果内容较多，使用多个单行注释
- 方法内注释只在重要逻辑、复杂逻辑、需要补充说明的地方使用

## 代码质量

- 使用变量前进行判断空值、异常类型和异常值（null、undefined、NaN、空数组/对象）
- 使用 `const` 声明不可变绑定，`let` 声明可变绑定，禁止使用 `var`
- 使用 `===`/`!==` 严格相等，禁止 `==`/`!=` 隐式类型转换
- 文件、连接、句柄等在不用时记得释放（关闭流、清理事件监听器）
- 异步操作使用 async/await，避免回调地狱
- 注意内存泄漏：及时移除事件监听器、清理定时器、避免闭包长引用大对象
- 方法只做一件事。
