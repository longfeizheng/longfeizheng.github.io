---
layout: post
title: Spring IOC 与 DI 是什么：饭店后厨配菜，控制反转到底反转了什么
categories: Spring
description: 用饭店后厨配菜的故事讲透 Spring IOC 与 DI：控制反转反转的是对象的创建权，依赖注入是把依赖送上门的方式，构造器、Setter、字段注入怎么选，@Autowired 按类型与 @Resource 按名称的区别，附面试一句话答案。
keywords: Spring, IOC, DI, 控制反转, 依赖注入, Autowired, Resource, 面试
---

## 故事场景：厨师炒菜，还要自己去菜市场买菜

想象一家小饭店，后厨只有一位厨师。客人点一份番茄炒蛋，厨师得先放下锅，跑去菜市场买番茄、买鸡蛋，回来再切、再炒。下一位客人点青椒肉丝，他又跑一趟买青椒、买猪肉。

问题在哪？厨师的手艺没毛病，但他把一半时间花在了**采购**上。更糟的是，菜市场今天没番茄，整道菜就做不成；想换一家供应商，还得厨师本人改路线、重新认路。

后来饭店请了个配菜员。厨师上班前把单子写好：「我要番茄、鸡蛋、青椒、猪肉。」开工时，配菜员已经把洗净切好的食材整齐摆在案板上。厨师只管炒，买什么、去哪买、怎么洗切，全不用操心。换供应商？那是配菜员的事，厨师连锅都不用放下。

这就是 Spring 的 **IOC（Inversion of Control，控制反转）**：

- **厨师就是你的业务对象**，比如一个 `OrderService`；
- **食材就是它依赖的对象**，比如 `OrderDao`、`PayService`；
- **配菜员就是 Spring 容器**，负责把依赖准备好、送上门；
- **「反转」反转的是控制权**：以前对象自己 `new` 依赖（厨师自己买菜），现在把创建和组装的权力交给了容器（配菜员统一采购）。

一句话先记住：**IOC 不是一种技术，是一种权力交接——对象不再自己创建依赖，而是声明「我需要什么」，等容器送来。**

## 第一问：没有 Spring 时，代码长什么样

先看厨师自己买菜的写法：

```java
public class OrderService {
    // 自己 new，自己决定用哪个实现
    private OrderDao orderDao = new MySqlOrderDao();
    private PayService payService = new AliPayService();

    public void createOrder() {
        orderDao.save();
        payService.pay();
    }
}
```

这段代码有三个毛病，正是面试官想听的：

1. **强耦合**：`OrderService` 和 `MySqlOrderDao` 焊死在一起。想换成别的实现，必须改源码、重新编译。
2. **难测试**：写单元测试时，你没法塞一个假的 `OrderDao` 进去，只能连着真数据库一起测，慢还容易互相干扰。
3. **重复创建**：每个用到 `OrderDao` 的地方都自己 `new` 一份，对象满天飞，谁也不知道全系统到底有几个。

用上 Spring 之后，厨师只写单子：

```java
@Service
public class OrderService {
    private final OrderDao orderDao;
    private final PayService payService;

    // 只声明需要什么，不关心从哪来
    public OrderService(OrderDao orderDao, PayService payService) {
        this.orderDao = orderDao;
        this.payService = payService;
    }

    public void createOrder() {
        orderDao.save();
        payService.pay();
    }
}
```

`OrderDao` 和 `PayService` 的实例由 Spring 容器创建好、通过构造器送进来。`OrderService` 甚至不知道送来的是哪个实现类，只认接口。换实现、换配置，都是容器的事——这就是「控制反转」落到代码上的样子。

## 第二问：IOC 和 DI 到底是什么关系

这是最容易被问住的一问，很多人把两个词混着用。分清它们只要一句话：

- **IOC 是思想**：把对象的创建权从对象自己手里，反转到外部容器手里。回答的是「谁说了算」。
- **DI（Dependency Injection，依赖注入）是实现 IOC 的手段**：容器把依赖「注入」给对象。回答的是「怎么送上门」。

还用饭店打比方：IOC 是饭店定下的规矩——「厨师不许自己买菜」；DI 是配菜员具体的送菜方式——是开工前一次性摆上案板（构造器注入），还是炒到一半再递过来（Setter 注入）。

所以面试时标准答法是：**IOC 是原则，DI 是 Spring 落地这个原则的主要方式。** 只说「IOC 就是 DI」会显得没分清层次，补上这一句就稳了。

顺带分清另一个概念：被容器管理的对象叫 **Bean**，管理它们的「配菜员」叫 **IOC 容器**，在 Spring 里最常见的实现是 `ApplicationContext`（它的底层是 `BeanFactory`，前者功能更全，日常开发基本都用前者）。容器启动时会扫描配置，把 Bean 一个个创建好、把依赖关系组装好，之后谁要用什么，直接从容器里拿现成的。

## 第三问：依赖有哪几种送法，怎么选

DI 常见的注入方式有三种，面试必问，结论先行：**优先构造器注入，Setter 注入次之，字段注入不推荐。**

### 构造器注入：开工前食材全摆齐

就是上面 `OrderService` 的写法。它的好处是：

- 依赖在对象创建时就必须齐全，缺了直接启动失败，不会运行到一半才报空指针；
- 字段可以声明为 `final`，创建后不可变，线程更安全；
- 写单元测试时直接 `new OrderService(假Dao, 假Pay)` 就能测，不需要启动 Spring。

只有一个构造器时，`@Autowired` 可以省略，Spring 会自动用它注入。Spring 官方文档也推荐构造器注入处理必需依赖。

### Setter 注入：炒到一半再递菜

```java
@Service
public class OrderService {
    private OrderDao orderDao;

    @Autowired
    public void setOrderDao(OrderDao orderDao) {
        this.orderDao = orderDao;
    }
}
```

适合**可选依赖**：没有它对象也能工作，有了更好。缺点是对象创建完、Setter 还没调用的瞬间，依赖是空的；而且字段不能是 `final`，谁都能在运行时把它换掉。

### 字段注入：写起来最省事，坑也最隐蔽

```java
@Service
public class OrderService {
    @Autowired
    private OrderDao orderDao; // 一行搞定
}
```

看着清爽，但问题一串：依赖被藏在字段里，看类定义不知道它到底需要什么；字段不能是 `final`；不启动 Spring 容器就没法给它赋值，单元测试只能靠反射硬塞。很多团队的代码规范直接禁用字段注入，面试时主动说一句「我不用字段注入，原因有三」，是加分项。

## 第四问：@Autowired 和 @Resource 有什么区别

两个注解都能注入，区别在「按什么找」：

| | `@Autowired` | `@Resource` |
|---|---|---|
| 出处 | Spring 自带 | Java 标准（JSR-250，Spring Boot 3 起在 `jakarta.annotation` 包） |
| 默认查找方式 | 先按**类型**找 | 先按**名称**找，找不到再按类型 |
| 找不到时 | 默认报错，可用 `required = false` 放宽 | 报错 |
| 配合限定 | `@Qualifier("bean名字")` | 直接写 `@Resource(name = "bean名字")` |

最常见的坑：一个接口有两个实现类，比如 `PayService` 有支付宝版和微信版，容器里有两个同类型的 Bean。这时只写 `@Autowired`，Spring 按类型找会找到两个，当场报 `NoUniqueBeanDefinitionException`。解法是加 `@Qualifier` 指定名字，或者在某个实现上加 `@Primary` 表示「默认选我」。

面试追问常到这一层就够了：**同类型多个 Bean 时，`@Autowired` 要靠 `@Qualifier` 或 `@Primary` 消歧义；`@Resource` 先按名字找，天然不容易撞。**

## 第五问：循环依赖是怎么回事

厨师 A 等厨师 B 的菜，厨师 B 又等厨师 A 的菜，谁也开不了工——这就是**循环依赖**：`A` 依赖 `B`，`B` 又依赖 `A`。

Spring 的处理分两种情况：

- **构造器注入的循环依赖**：无解。A 创建时需要完整的 B，B 创建时需要完整的 A，死锁，启动直接报错。这其实是好事——它逼你发现设计问题，两个类互相依赖往往说明职责没拆干净，该抽出第三个类。
- **Setter / 字段注入的循环依赖**：老版本 Spring 能靠「三级缓存」提前暴露半成品对象来解开。但注意，**Spring Boot 2.6 起默认禁止循环依赖**，哪怕是 Setter 注入也会启动报错，需要显式打开 `spring.main.allow-circular-references=true` 才放行。

所以现在面试的标准答案是：**循环依赖优先靠重构设计解决，而不是靠打开开关硬扛。** 知道三级缓存是加分，但知道「新版默认不让用」更显功力。

## 一张表记住今天的内容

| 问题 | 一句话答案 |
|---|---|
| 什么是 IOC | 把对象创建权从对象自己反转给容器，对象只声明需要什么 |
| 什么是 DI | 容器把依赖注入给对象，是实现 IOC 的手段 |
| IOC 与 DI 关系 | IOC 是思想，DI 是落地方式 |
| 注入方式怎么选 | 必需依赖用构造器，可选依赖用 Setter，字段注入不推荐 |
| `@Autowired` vs `@Resource` | 前者先按类型（Spring 的），后者先按名称（Java 标准的） |
| 同类型多个 Bean | `@Qualifier` 指定名字，或 `@Primary` 定默认 |
| 循环依赖 | 构造器注入无解；Spring Boot 2.6+ 默认禁止，先重构设计 |
| IOC 解决什么问题 | 解耦、易测试、对象统一管理（默认单例） |

## 文末留一句话

下次面试官问「什么是 Spring 的 IOC」，别从定义开始背，先讲这间饭店：厨师不再自己跑菜市场，写好单子等配菜员送上门。**反转的是对象的创建权，DI 是送菜的方式，构造器注入是开工前把食材一次摆齐。** 再顺着讲到 `@Autowired` 按类型找、多个实现要消歧义、循环依赖新版默认禁止，这道题从思想到细节就全覆盖了。

---

和这篇搭着看：容器把 Bean 送上门之后，这个 Bean 从出生到销毁要经历哪些关卡，见那篇[《Bean 的生命周期》](/2016/11/08/spring-bean/)，正好接在这篇的「配菜员」后面；想看看 `@Component`、`@Scope` 这些标记 Bean 的注解怎么用，见[《spring 框架注解的用法分析》](/2017/02/27/spring-annotation/)，这篇讲「为什么要注入」，那篇讲「用什么注解标记」，一对。

> 动手验证：写一个最小 Spring Boot 项目，故意给一个接口写两个实现类，只用 `@Autowired` 注入，看启动时报的 `NoUniqueBeanDefinitionException` 长什么样；再分别用 `@Qualifier` 和 `@Primary` 修好它。最后把注入改成构造器方式，写一个不启动容器的单元测试，手动 `new` 出对象塞假依赖——亲手走一遍，IOC 的好处就不用背了。想在云上练手可以看我整理的[云服务器选购指南](https://go.52upload.cn/articles/vps-guide.html)，新客首单很便宜，别买贵了；算时间、转格式这类小活儿，我的在线工具箱 [itupload.cn](https://itupload.cn) 打开就能用。
