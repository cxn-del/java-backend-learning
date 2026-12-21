# 面向对象复习提纲（2026-12-21）

> 配合任务：12-22 上午系统复习，每学完一节合上资料自己讲一遍。

## 1. 类与对象

- 类 = 模板，对象 = `new` 出来的实例
- 成员变量有默认值；局部变量必须先赋值才能用
- **构造方法**：方法名与类名相同、没有返回值类型、可以重载、不能被子类继承/重写；不写时编译器生成默认无参构造；写了有参构造后默认无参就不存在了
- `this`：当前对象；`this(...)` 调用本类其他构造方法（必须在第一行）
- `super`：父类引用；子类构造方法第一行默认 `super()`
- **初始化顺序**：父类静态变量/静态代码块 → 子类静态变量/静态代码块 → 父类实例变量/实例代码块 → 父类构造方法 → 子类实例变量/实例代码块 → 子类构造方法

## 2. 封装与访问修饰符

`private` 属性 + `public` getter/setter，隐藏实现细节。

| 修饰符 | 本类 | 同包 | 子类（不同包） | 其他 |
|---|---|---|---|---|
| private | ✓ | ✗ | ✗ | ✗ |
| 默认（不写） | ✓ | ✓ | ✗ | ✗ |
| protected | ✓ | ✓ | ✓ | ✗ |
| public | ✓ | ✓ | ✓ | ✓ |

## 3. static 与 final

- `static`：属于类，类加载时初始化一次；用类名访问；静态方法里不能直接用非静态成员和 `this`
- `final`：修饰类 → 不能被继承；修饰方法 → 不能被重写；修饰变量 → 只能赋值一次（引用不可变，但对象内部属性可变）

## 4. 继承、重写、重载

- `extends`：Java 单继承；子类拥有父类非 private 成员
- **重写 Override**：子类重新实现父类方法。方法名、参数列表相同；返回值可以是子类（协变）；访问权限不能更小；不能抛出更宽的受检异常。运行期动态绑定
- **重载 Overload**：同一个类中，方法名相同、参数列表不同；与返回值无关。编译期就确定调用哪个

## 5. 多态（重点）

- 三个条件：**继承 + 重写 + 父类引用指向子类对象**
- `Fu f = new Zi();`
  - 方法：**编译看左边，运行看右边**（实际调用子类重写的方法）
  - 成员变量：没有多态，看左边
  - 静态方法、private 方法、构造器不能被重写
- 向上转型自动；向下转型要强制，先用 `instanceof` 判断

## 6. 抽象类 vs 接口

| | 抽象类 abstract class | 接口 interface |
|---|---|---|
| 关系 | is-a，模板/共性 | can-do，能力/规范 |
| 继承 | 单继承 | 一个类可实现多个 |
| 成员变量 | 任意 | 默认 `public static final` |
| 方法 | 抽象方法 + 普通方法 | 默认 `public abstract`；JDK 8 起有 `default`/`static` 方法 |
| 构造方法 | 有 | 无 |

## 7. Object 与 equals / hashCode（今天的重点）

- `Object` 常用方法：`equals`、`hashCode`、`toString`、`getClass`、`clone`
- `Object.equals` 默认就是 `==`（比较地址）
- 重写 `equals` 比较内容，要满足：自反性、对称性、传递性、一致性、非空性
- **hashCode 契约**：`equals` 相等的两个对象，`hashCode` 必须相等；反之不要求
- **为什么必须一起重写**：HashMap 先用 `hashCode` 算桶位置，定位到桶后再用 `equals` 比较 key。只重写 equals 不重写 hashCode → 内容相同的两个 key 落入不同桶 → 查不到、能重复放入
- `==` vs `equals`：`==` 基本类型比值，引用类型比地址；`equals` 默认比地址，重写后比内容

```java
public class Student {
    private String name;
    private int age;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Student s = (Student) o;
        return age == s.age && Objects.equals(name, s.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}
```

## 8. 值传递（最容易错）

- **Java 只有值传递**：基本类型传值的拷贝；对象传的是"引用（地址）的拷贝"
- 方法内给参数重新赋值，不影响外部变量
- 方法内通过引用修改对象的属性，会影响外部
- 经典题：`swap(a, b)` 交换不了基本类型；交换数组元素/对象字段可以

## 9. String

- 不可变：内部字符数组是 final 且不对外暴露，所有"修改"都返回新对象
- 好处：常量池复用、线程安全、hashCode 可缓存（适合做 HashMap 的 key）
- `"abc"` 在字符串常量池；`new String("abc")` 在堆里；`==` 比地址，比较内容用 `equals`
- `StringBuilder`（可变、线程不安全、快） / `StringBuffer`（线程安全、慢）；频繁拼接用 StringBuilder

## 10. 包装类与自动装箱

- `int` ↔ `Integer` 自动装箱/拆箱
- `Integer` 缓存 **-128 ~ 127**：`Integer a = 127, b = 127; a == b` 为 true；换成 128 为 false；比较一律用 `equals`
- 拆箱时若对象为 null 会 NPE

## 11. 了解即可

- 内部类：成员内部类、静态内部类、局部内部类、匿名内部类；匿名内部类 → Lambda（函数式接口）
- 泛型：编译期类型检查，运行期类型擦除；不能 `new T()`、不能 `instanceof List<String>`
- 反射：`Class` 对象的三种获取方式 `类名.class` / `对象.getClass()` / `Class.forName()`
- 深浅拷贝：`Object.clone` 默认浅拷贝
