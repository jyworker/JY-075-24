# 修复 TagLengthString 格式化问题

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-24

---

**User**

修复  TagLengthString.toString()  中使用  "%02d"  格式化 length 字段，当 value 字符数超过 99 时输出超过 2 位数字，破坏 TLV 格式规范的问题，应在赋值时校验 value 长度不超过 99，否则抛出  IllegalArgumentException  并说明字段最大长度限制。

**Assistant**

我来帮你修复这个问题。首先让我找到 `TagLengthString` 类的位置。

让我再查看一下 validator 和其他相关类，了解项目中的校验模式。



现在我理解了问题。TLV 格式中 length 字段固定为 2 位数字（`%02d`），所以 value 长度不能超过 99。我需要在赋值时进行校验。让我开始修改。



现在修改 `TagLengthString` 类，添加长度校验。由于使用了 Lombok 的 `@Setter`，我需要移除它并手动实现 setter 来添加校验逻辑。



现在更新测试类，添加校验相关的测试用例。



现在添加具体的测试方法：





让我检查一下文件内容，确保没有重复的测试方法：






文件内容正确。现在让我运行测试来验证修改是否正确。先看看项目的构建配置。





这是 Maven 项目。让我运行 TagLengthString 的测试：








测试通过了！让我也运行一下相关的测试，确保没有破坏其他功能。让我检查一下是否有子类或其他依赖可能受影响。








解码器也通过 `setValue` 来设置值，这是合理的——因为 TLV 格式的 length 字段本身就是 2 位数字，所以解码出的 value 长度不会超过 99。让我运行更多相关测试确保一切正常：






解码器测试也通过了。让我再运行一下完整的测试套件确保没有问题：










所有测试都通过了！让我更新任务状态。









修复已完成。以下是修改总结：

## 问题分析

[TagLengthString.toString()](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-24/src/main/java/com/emv/qrcode/core/model/mpm/TagLengthString.java#L65-L72) 方法中使用 `%02d` 格式化 length 字段，该格式固定输出 2 位数字。当 value 字符数超过 99 时，长度值会超过 2 位，破坏 TLV 格式规范。

## 修复内容

### 1. [TagLengthString.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-24/src/main/java/com/emv/qrcode/core/model/mpm/TagLengthString.java)

- 移除了 Lombok 的 `@Setter` 注解，手动实现 setter 以加入校验逻辑
- 添加常量 `MAX_VALUE_LENGTH = 99`
- 在 `setValue()` 方法中添加长度校验：value 非 null 且长度超过 99 时，抛出 `IllegalArgumentException`，异常信息为 `"Value length must not exceed 99 characters"`
- 构造函数改为调用 `setValue()` 以复用校验逻辑

### 2. [TagLengthStringTest.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-24/src/test/java/com/emv/qrcode/core/model/mpm/TagLengthStringTest.java)

新增 3 个测试用例：
- `testSuccessToStringWhenValueLengthIs99` — 验证长度为 99 时正常工作（边界值）
- `testFailConstructorWhenValueLengthExceeds99` — 验证构造函数中超长值抛出异常
- `testFailSetterWhenValueLengthExceeds99` — 验证 setter 中超长值抛出异常

所有测试均已通过。

---

