---
layout: post
title: ArrayList 扩容机制：饭桌坐不下换大桌，面试再问也不慌
categories: Java
description: 用饭馆换大桌的故事讲透 ArrayList 扩容机制：底层是定长数组、默认容量 10、满了按 1.5 倍换桌拷贝，为什么偏偏是 1.5 倍，以及怎么用预分配少换几次桌，附面试一句话答案。
keywords: ArrayList, 扩容, 动态数组, 1.5倍扩容, ensureCapacity, 面试
---

## 故事场景：团建订了 10 人桌，来了第 11 个人

公司团建去饭馆吃饭，你提前订了一张 10 人桌。菜上齐了，10 个人刚坐满，第 11 个同事推门进来——怎么办？

你不能在原桌上硬加一把椅子：桌子是死的，边上就是墙，加椅子没地方摆。服务员的做法是：**换一张更大的桌子，再把 10 道菜一道一道端过去**，第 11 个人这才有地方坐。

这就是 `ArrayList` 扩容的全部真相：

- **饭桌就是底层数组**：`ArrayList` 里面藏着一个 `Object[]`，长度定死，坐满了就不能再加人；
- **换桌就是扩容**：满了就造一个更大的新数组，把老元素一个一个拷过去，再接纳新人；
- **新桌子比旧桌子大 1.5 倍**：10 人桌换 15 人桌，15 人桌换 22 人桌（15 + 15 / 2 = 22，向下取整）。

一句话先记住：**ArrayList 不是会自己长大的桌子，它是坐满就换一张 1.5 倍大桌子、再把菜全端过去的饭馆。**

## 第一问：ArrayList 底下到底是什么

先把这张"桌子"翻出来看一眼（JDK 8 的源码，JDK 11/17 大同小异）：

```java
public class ArrayList<E> extends AbstractList<E> {
transient Object[] elementData; // 真正装东西的数组，就是这张桌子

private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};
private static final int DEFAULT_CAPACITY = 10;
}
```

关键点就两个：

1. **桌子是 `Object[]` 定长数组**：数组一旦 `new` 出来长度就改不了，这是 Java 数组的铁律。所以"扩容"从来不是把旧数组拉长，而是**造新数组、拷数据、换引用**三步走。
2. **`new ArrayList<>()` 的时候桌子还没摆出来**：无参构造只给了个空数组占位，`elementData` 长度是 0。等你第一次 `add`，它才按默认容量 10 把桌子支起来。这个"第一次用才给 10 个位置"的设计叫**懒加载**——桌子没人来就不占地方。

```java
List<String> list = new ArrayList<>(); // 此时 elementData.length == 0
list.add("第一位客人"); // 第一次 add，桌子支起来，容量变成 10
```

面试官常追问："`new ArrayList<>()` 容量到底是 0 还是 10？"标准答案是：**刚 new 完是 0，第一次 add 之后是 10。** 只答一个数就掉坑里了。

## 第二问：桌子满了，到底怎么换

第 11 个人进门那一刻，`add` 方法里发生了什么：

```java
public boolean add(E e) {
ensureCapacityInternal(size + 1); // 先问：还坐得下吗
elementData[size++] = e; // 坐得下才落座
return true;
}

private void ensureCapacityInternal(int minCapacity) {
if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity); // 第一次：至少给 10
}
ensureExplicitCapacity(minCapacity);
}

private void ensureExplicitCapacity(int minCapacity) {
modCount++;
if (minCapacity - elementData.length > 0)
grow(minCapacity); // 坐不下了，换桌
}
```

真正的换桌在 `grow` 里，三行就是全部：

```java
private void grow(int minCapacity) {
int oldCapacity = elementData.length; // 旧桌子多大
int newCapacity = oldCapacity + (oldCapacity >> 1); // 新桌子 = 旧桌子 + 旧桌子的一半
if (newCapacity - minCapacity < 0)
newCapacity = minCapacity; // 一次加太多人？按实际需要给
if (newCapacity - MAX_ARRAY_SIZE > 0)
newCapacity = hugeCapacity(minCapacity); // 大到离谱？封顶处理
elementData = Arrays.copyOf(elementData, newCapacity); // 造新桌子、把菜端过去
}
```

所以一次扩容的完整流程是：**算新容量（旧 × 1.5）→ `Arrays.copyOf` 造新数组并把老元素全拷过去 → `elementData` 指向新数组、旧数组等着被回收。** 满了才换，没满绝不提前换；一次只换一张，不会连换两张。

注意 `newCapacity = oldCapacity + (oldCapacity >> 1)` 里的 `>> 1` 是右移一位，等于除以 2 再向下取整：10 → 15，15 → 22，22 → 33。容量序列就是 10、15、22、33、49……面试手写这个数列，照着 1.5 倍往上推就行。

还有一个冷知识：**`size()` 是坐了几个人，容量是桌子能坐几个人**，两者不是一回事。`ArrayList` 没有公开方法能直接问容量，想看容量只能反射去扒 `elementData.length`。面试官问"怎么知道当前容量"，答"反射看 elementData 长度"就够了。

## 第三问：为什么偏偏是 1.5 倍，不是 2 倍

这是扩容机制里最值得聊的一问。换桌的代价是**全桌菜都要重新端一遍**——拷贝是 O(n) 的操作，人越多、端菜越久。所以倍数选多少，是"浪费空间"和"换桌频率"之间的一笔账：

- **翻 2 倍（比如 HashMap 的做法）**：换桌次数少，但新桌子经常一半空着。10 人桌换 20 人桌，来了 11 个人，9 个座位空着——饭馆老板心疼。
- **翻 1.2 倍**：空座少了，但人一多就得换桌，刚端完菜又要再端一遍，服务员跑断腿。
- **翻 1.5 倍**：两头各退一步。空座不算多，换桌也不算勤，是通用列表场景下的经验折中值。

记住这个对比就行：**HashMap 扩容翻 2 倍，因为它按哈希桶算账、怕冲突；ArrayList 扩容翻 1.5 倍，因为它按顺序排座位、怕浪费。** 面试官问"为什么是 1.5"，就答这一句"浪费与频率的折中"，再补一句"每次扩容都要全量拷贝，代价是 O(n)"，这题就满分了。

顺带说一句上限：`MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8`，容量顶到这个数就不再按 1.5 倍翻了，再往上要么给 `Integer.MAX_VALUE`，要么直接抛 `OutOfMemoryError`。日常写代码碰不到这条线，知道有封顶就行。

## 第四问：聪明人怎么少换几次桌

如果你早就知道今晚要来 100 个人，还让服务员从 10 人桌一路换到 15、22、33……一路端菜吗？当然不——**提前订一张 100 人桌**：

```java
// 写法一：构造时直接定容量
List<String> list = new ArrayList<>(100);

// 写法二：先建后扩，效果一样
List<String> list = new ArrayList<>();
list.ensureCapacity(100);
```

`ensureCapacity(100)` 就是提前打电话订桌：容量一步给到 100，后面 100 次 `add` 都不用再换桌，一次拷贝都不发生。

反过来，最亏的写法是这样的：

```java
List<String> list = new ArrayList<>();
for (int i = 0; i < 100000; i++) {
list.add("客人" + i); // 从 10 一路扩到 15、22、33……换十几次桌，每次全量拷贝
}
```

10 万次 `add` 触发十几次扩容，拷贝的元素总量是几十万级别。循环里往 `ArrayList` 加大量数据之前，先 `ensureCapacity` 或者构造时给容量，是面试里"性能优化"类追问的标准答案。

还有两个顺带要分清的坑：

- **`trimToSize()` 是退桌**：人走完了想把大桌子换回小桌子省地方，调它可以把容量缩到刚好等于 `size()`。但缩了之后再加人又要重新扩容，别没事就调。
- **中间插队不是换桌，是挪椅子**：`add(index, e)` 在桌子中间插一个人，不用换桌，但要把后面所有人往后挪一位（`System.arraycopy`），代价也是 O(n)。所以 ArrayList 随机取是 O(1)，中间插、中间删都是 O(n)。

## 第五问：和 LinkedList 的老账该怎么算

扩容讲完了，面试官很可能顺手翻旧账："那 ArrayList 和 LinkedList 到底怎么选？"这就是之前那篇数组与链表的续篇，结论一句话：

- **经常按编号找人、只在末尾加人 → ArrayList**：数组按下标直接定位，O(1)；末尾加人大多不用挪椅子，偶尔换次桌也能接受。
- **经常在中间插队、删人 → LinkedList**：链表改几个指针就行，不用整桌挪椅子；但按编号找人要从头一个一个数，O(n)。

```java
list.get(5000); // ArrayList：直接走到 5000 号座位，O(1)
list.add(0, "插队"); // ArrayList：后面所有人挪一位，O(n)
// LinkedList：改两个指针，O(1)（但找位置本身要先走到那儿）
```

所以选型没有银弹：**读多写少、爱查编号，用 ArrayList；插删频繁、少按编号查，用 LinkedList。** 顺带记住，`LinkedList` 没有"扩容"这回事——它本来就没有桌子，每来一个人现搬一把椅子，代价在别处。

## 一张表记住今天的内容

| | ArrayList 扩容 |
|---|---|
| 底层 | `Object[]` 定长数组，长度改不了 |
| 默认容量 | `new` 完是 0，第一次 `add` 后是 10 |
| 扩容倍数 | 旧容量 × 1.5（`old + (old >> 1)`），10 → 15 → 22 → 33 |
| 扩容代价 | 全量拷贝，O(n)；满了才扩 |
| 扩容上限 | `Integer.MAX_VALUE - 8`，再往上抛 OOM |
| 避坑 | 数据量已知时先 `new ArrayList<>(n)` 或 `ensureCapacity(n)` |
| 中间插入 | 不扩容，但要 `System.arraycopy` 挪元素，O(n) |

## 文末留一句话

下次面试官问"ArrayList 是怎么扩容的"，别从定义开始背，先讲这间饭馆：桌子是定长的 `Object[]`，坐满就换一张 1.5 倍大的新桌子、把菜全端过去。**无参构造先是 0、第一次加人才变 10；换桌只发生在坐满的那一刻；1.5 倍是浪费与频率之间的折中；** 至于数据量已知时为什么要先 `ensureCapacity`、中间插队为什么贵，顺着这个故事讲下去，答案自己就出来了。

---

和这篇搭着看：数组和链表这对老冤家为什么一个靠编号找人、一个靠指针串人，见那篇[《数组链表还分不清？龙门客栈 VS 流水客栈，保你秒懂》](/2025/06/15/【小白避坑】数组链表还分不清？龙门客栈VS流水客栈，保你秒懂/)，这篇讲"一张桌子怎么换大"、那篇讲"两家客栈怎么住人"，正好一对；想看看另一个天天扩容的数据结构是怎么翻倍的，见[《HashMap 底层原理》](/2026/10/24/HashMap底层原理/)，它扩容翻 2 倍、还要重新算哈希分桶，和 ArrayList 的 1.5 倍正好对照着记。

> 动手验证：写个小循环往 `ArrayList` 里加 100 个元素，每加 10 个用反射打印一次 `elementData.length`，亲眼看看容量是怎么从 10 跳到 15、再跳到 22 的；再把 `new ArrayList<>(100)` 的版本跑一遍，对比两次扩容次数——预分配省掉的拷贝，数字会自己说话。想在云上练手可以看我整理的[云服务器选购指南](https://go.52upload.cn/articles/vps-guide.html)，新客首单很便宜，别买贵了；算时间、转格式这类小活儿，我的在线工具箱 [itupload.cn](https://itupload.cn) 打开就能用。
