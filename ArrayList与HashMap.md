# Java 集合高频面试笔记：ArrayList 与 HashMap（JDK 21）

> 适用场景：Java 中高级开发面试、源码复盘、技术知识库整理。基于 OpenJDK 21 常见实现进行说明；API 规范与具体实现细节需区分。

## 目录

1. [一分钟速记](#一一分钟速记)
2. [集合框架知识图谱](#二集合框架知识图谱)
3. [ArrayList：底层与扩容](#三arraylist底层与扩容)
4. [HashMap：底层与扩容](#四hashmap底层与扩容)
5. [HashMap 高频面试问答](#五hashmap-高频面试问答)
6. [线程安全与 ConcurrentHashMap](#六线程安全与-concurrenthashmap)
7. [代码题与业务场景](#七代码题与业务场景)
8. [时间复杂度及选型表](#八时间复杂度及选型表)
9. [面试易错点清单](#九面试易错点清单)
10. [60 秒标准回答](#十60-秒标准回答)

---

## 一、一分钟速记

| 考点 | ArrayList | HashMap |
|---|---|---|
| 底层结构 | `Object[]` 动态数组 | 桶数组 + 链表 + 红黑树 |
| 默认无参构造 | 空数组，首次单个 `add` 分配容量 10 | 尚未分配桶数组，首次 `put` 通常分配容量 16 |
| 常规扩容 | 约 1.5 倍 | 通常 2 倍 |
| 主要触发条件 | 所需元素数量超过数组容量 | 新增映射后 `size > threshold`；树化时容量小于 64 也可能优先扩容 |
| 默认负载因子 | 不适用 | 0.75 |
| 树化阈值 | 不适用 | `TREEIFY_THRESHOLD = 8`，且桶数组容量至少 64 |
| 典型时间复杂度 | `get(index)` 为 O(1)，尾插均摊 O(1) | `get/put` 期望 O(1) |
| 线程安全 | 否 | 否 |
| null | 允许 null 元素 | 允许一个 null Key 和多个 null Value |

**记忆公式：**

- ArrayList：**延迟初始化、通常 1.5 倍、数组复制、尾插均摊 O(1)**。
- HashMap：**2 的幂容量、扰动哈希、0.75 负载因子、2 倍扩容、链表/红黑树、线程不安全**。
- HashMap 默认容量 16 时，阈值 `16 × 0.75 = 12`，**第 13 个不同 Key** 触发由元素数量引起的扩容。

---

## 二、集合框架知识图谱

```text
Iterable
└── Collection
    ├── List
    │   ├── ArrayList      // 动态数组
    │   └── LinkedList     // 双向链表
    ├── Set
    │   ├── HashSet        // 基于 HashMap
    │   ├── LinkedHashSet  // 维护迭代顺序
    │   └── TreeSet        // 有序树结构
    └── Queue / Deque
        ├── ArrayDeque
        └── PriorityQueue

Map（独立于 Collection 接口体系）
├── HashMap
├── LinkedHashMap
├── TreeMap
└── ConcurrentHashMap
```

**常问：`Collection` 与 `Collections` 有何区别？**

- `Collection` 是集合体系的接口。
- `Collections` 是工具类，提供排序、包装同步集合、不可变视图等静态方法。

---

## 三、ArrayList：底层与扩容

### 3.1 底层数据结构

```java
transient Object[] elementData;  // 底层数组
private int size;                // 已存储元素数
private static final int DEFAULT_CAPACITY = 10;
```

- `size` 表示逻辑元素个数，`elementData.length` 表示容量。
- `ArrayList` 允许重复元素与 null；按索引访问很快。
- 元素连续存放在**引用数组**中；列表中的对象本身不一定连续存放。

### 3.2 默认容量到底是多少？

```java
List<String> a = new ArrayList<>();   // 先指向共享空数组
List<String> b = new ArrayList<>(0);  // 显式容量为 0，使用另一种空数组标记
List<String> c = new ArrayList<>(8);  // 立即分配容量 8
```

- `a` 第一次 `add`：底层数组容量通常变为 **10**。
- `b` 第一次 `add`：底层数组容量通常变为 **1**。
- `c` 第一次 `add`：容量仍为 **8**。

> 面试陷阱：默认“初始容量 10”通常是指首次添加时获得的容量，不是无参构造时立刻分配长度为 10 的数组。

### 3.3 `add()` 与 `grow()` 的核心流程

```text
list.add(e)
    ↓
检查 size 是否达到 elementData.length
    ├── 否：elementData[size++] = e
    └── 是：grow(minCapacity)
               ↓
        根据当前容量与所需容量计算新容量
               ↓
        Arrays.copyOf(elementData, newCapacity)
               ↓
        新数组接收旧引用 + 追加元素
```

JDK 21 扩容的**关键逻辑（摘取关键调用，非完整源码）**：

```java
int newCapacity = ArraysSupport.newLength(
    oldCapacity,
    minCapacity - oldCapacity, // 至少需要增加多少
    oldCapacity >> 1           // 首选增长量：原容量的一半
);
elementData = Arrays.copyOf(elementData, newCapacity);
```

常见单个元素追加时的容量序列：

```text
10 → 15 → 22 → 33 → 49 → 73 → 109 → ...
```

**三个重要细节：**

1. 容量不是永远严格乘以 1.5：采用整数移位，有取整；批量插入时还必须满足实际所需的最小容量。
2. 扩容时 `Arrays.copyOf` 复制的是**对象引用**，不是对象深拷贝。
3. 扩容时会创建新数组，因此瞬间可能同时存在新旧两个数组，带来额外内存分配与 GC 压力。

### 3.4 为什么是 1.5 倍？

扩容策略是时间与空间的折中：

- 增长太少：频繁分配数组并复制元素。
- 增长太多：预留容量更多、内存占用可能更高。
- 1.5 倍与 2 倍都能让连续尾部追加达到**均摊 O(1)**；JDK 的具体倍率属于实现策略，不是 API 的永久承诺。

### 3.5 ArrayList 时间复杂度

| 操作 | 复杂度 | 原因 |
|---|---|---|
| `get(index)` | O(1) | 数组按下标定位 |
| `set(index, v)` | O(1) | 原位置更新引用 |
| `add(v)` 尾插 | 均摊 O(1) | 偶尔扩容需要 O(n) 复制 |
| `add(index, v)` | O(n) | 插入位置之后的元素整体后移 |
| `remove(index)` | O(n) | 删除位置之后的元素整体前移 |
| `contains(v)` | O(n) | 线性搜索 |
| `clear()` | O(n) | 清空已存元素引用 |

> “单次触发扩容的尾插为 O(n)”与“多次尾插均摊 O(1)”并不矛盾。

### 3.6 如何减少扩容？

```java
List<String> list = new ArrayList<>(100_000);
// 或已创建后：
list.ensureCapacity(100_000);
```

- 提前估计数据量，减少扩容复制。
- `clear()` 不会自动把底层容量减到 0；有需要时可调用 `trimToSize()`，但不要在高频写入时反复收缩。
- 对大量中间插入的场景，应先分析实际访问模式和数据规模；`LinkedList` **未必**比 `ArrayList` 快。

### 3.7 ArrayList 是线程安全的吗？

**不是。**并发修改可能导致覆盖写入、大小不一致和可见性问题。

常见替代方案：

- 外部同步或 `Collections.synchronizedList(...)`：需要注意迭代时依然要正确加锁。
- `CopyOnWriteArrayList`：适用于**读多写少**，修改时复制数组，写成本较高。

---

## 四、HashMap：底层与扩容

### 4.1 底层结构

JDK 8+ 的 HashMap 使用**桶数组 + 链表 + 红黑树**：

```text
table[0] → null
table[1] → Node A → Node B → Node C
table[2] → Node D
table[3] → TreeNode (红黑树桶)
...
```

普通节点主要保存：

```java
static class Node<K,V> implements Map.Entry<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
}
```

### 4.2 核心默认值

```java
DEFAULT_INITIAL_CAPACITY = 16;
DEFAULT_LOAD_FACTOR = 0.75f;
TREEIFY_THRESHOLD = 8;
UNTREEIFY_THRESHOLD = 6;
MIN_TREEIFY_CAPACITY = 64;
MAXIMUM_CAPACITY = 1 << 30;
```

初始化也通常是**延迟分配**：`new HashMap<>()` 刚创建时，桶数组尚未分配；首次放入元素时通常初始化成容量 16。

### 4.3 Key 如何映射到桶？

JDK 21 的扰动哈希关键逻辑：

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
        (h = key.hashCode()) ^ (h >>> 16);
}
```

桶索引：

```java
index = (table.length - 1) & hash;
```

**为什么要扰动？**容量为 2 的幂时索引主要看哈希低位，`h ^ (h >>> 16)` 使高 16 位也参与低位混合，改善部分不良哈希分布。

**为什么容量是 2 的幂？**

- 使用位与运算快速计算桶索引。
- 扩容为 2 倍后，旧节点只需留在原位置，或者移动 `oldIndex + oldCapacity`。
- 注意：哈希冲突依然可能发生，扰动无法保证绝不冲突。

### 4.4 `put()` 的执行流程

```text
put(key, value)
  ↓
计算 hash
  ↓
如果 table 未初始化，则 resize() 初始化
  ↓
index = (n - 1) & hash
  ↓
检查 table[index]
  ├─ 空桶：直接添加 Node
  ├─ Key 相同：覆盖旧 Value
  ├─ 链表桶：查找相同 Key；没有则追加节点，必要时触发树化判断
  └─ 树桶：执行红黑树插入 / 更新
  ↓
若是新增映射，size++
  ↓
若 size > threshold，resize()
```

判断 Key 相同，通常先比较已保存的哈希，再看 `==` 或 `equals()`。

### 4.5 负载因子与扩容阈值

```text
threshold = capacity × loadFactor
16 × 0.75 = 12
```

默认容量为 16 时，第 **13** 个不同 Key 成功新增之后，若未因其他原因提前扩容，则会触发扩容至 32。

常见容量、阈值：

| 桶容量 | 阈值（0.75） |
|---:|---:|
| 16 | 12 |
| 32 | 24 |
| 64 | 48 |
| 128 | 96 |
| 256 | 192 |

> 负载因子 0.75 是典型的空间和冲突成本折中，不是所有业务情况下的绝对最优。

### 4.6 `resize()` 为何不必重新计算每个 Key 的 `hashCode()`？

原容量为 16、扩容至 32，原桶索引 `j` 中的节点只会去两处：

```java
if ((e.hash & oldCap) == 0) {
    // 新索引仍是 j
} else {
    // 新索引是 j + oldCap
}
```

例如：

```text
oldCap = 16, newCap = 32, oldIndex = 3
hash =  3  →  3 & 16 = 0  → 新索引 3
hash = 19  → 19 & 16 = 16 → 新索引 19
```

这利用了节点中预先保存的 hash；对于常见链表桶可对已有节点重新链接，而不必为每个元素重新实例化 Node。

### 4.7 什么时候链表树化？

先记三个常量：

```text
TREEIFY_THRESHOLD     = 8
UNTREEIFY_THRESHOLD   = 6
MIN_TREEIFY_CAPACITY  = 64
```

- 容量 **小于 64** 时，执行 `treeifyBin()` 通常会**优先扩容**。
- 容量 **至少 64** 且冲突链表达到相关判断条件时，可能转换为红黑树。
- 精确源码细节：常见链表尾部追加路径中，已有 8 个节点，再插入第 **9** 个不同 Key 时，会触发 `treeifyBin()` 判断。因此“刚到第 8 个节点立即树化”并不严谨。
- 红黑树桶在扩容拆分后，节点较少的分支可能退化为链表；阈值 `6` 主要用于这类拆分路径，不能简单说“任意删除到 6 个就必定退化”。

**为什么选择红黑树？**相较普通链表，针对可良好组织的冲突节点，树结构能改善查找路径；红黑树的平衡调整通常比 AVL 更宽松。不过不能不加条件地声称所有极端冲突情况下的操作都严格是 O(log n)。

---

## 五、HashMap 高频面试问答

### Q1. HashMap 为什么不是线程安全的？

桶数组、链表、树、`size` 等共享状态没有被统一并发保护。多线程读写可能出现覆盖、丢失更新、可见性和结构不一致问题。JDK 8 的扩容实现改进不等于线程安全。

### Q2. JDK 7 与 JDK 8 的 HashMap 有哪些关键区别？

- JDK 7 主要使用数组 + 链表，扩容中的旧式转移实现存在并发链表成环风险。
- JDK 8+ 增加红黑树桶，普通链表插入倾向尾插，并利用扩容后的高低位链表拆分优化迁移。
- 两者都**不支持无同步的并发写入**。

### Q3. `hashCode()` 相同，`equals()` 必然相等吗？

不必然。相等对象必须有相同的 hashCode；不同对象也可能发生哈希碰撞。

```java
System.out.println("FB".hashCode() == "Ea".hashCode()); // true
System.out.println("FB".equals("Ea"));                   // false
```

### Q4. 为什么重写 `equals()` 时必须重写 `hashCode()`？

若逻辑相等的 Key 得到不同哈希，HashMap 可能把它们映射到不同桶，破坏 `get()`/`containsKey()` 的期望语义。

### Q5. HashMap 为什么建议使用不可变对象作为 Key？

修改 Key 中参与哈希和相等判断的字段后，原节点还在旧桶中，但后续查找可能定位到另一个桶，造成“对象还在 Map 内却查不到”的异常。

### Q6. HashMap 可以存储 null 吗？

可以有一个 null Key，且允许多个不同 Key 的 Value 为 null。null Key 的内部哈希为 0，桶索引为 0；同一个桶也可能存放其他 Key。

### Q7. `get(key) == null` 能判断 Key 不存在吗？

不能，可能存在 `key → null` 映射；应使用 `containsKey(key)`。

### Q8. `put()` 和 `putIfAbsent()` 有什么区别？

`put()` 会写入新 Value；`putIfAbsent()` 仅在不存在映射或该 Key 当前映射为 null 时写入。

### Q9. 为什么 HashMap 的迭代顺序不可靠？

桶的位置取决于哈希、容量、扩容及内部结构，不承诺插入顺序；要求插入顺序可用 `LinkedHashMap`，要求按 Key 比较顺序可用 `TreeMap`。

### Q10. HashMap 的迭代复杂度是多少？

典型为 **O(capacity + size)**，而不是简单的 O(size)。过大的初始容量也可能使遍历不必要地变慢。

### Q11. 为什么 `HashSet` 能去重？

`HashSet` 内部以元素作为 HashMap 的 Key，Value 使用固定占位对象。去重基于元素的 hashCode/equals 约定。

### Q12. HashMap 何时触发 Fail-Fast？

迭代器记录期望修改计数 `expectedModCount`，检测到不符合预期的结构修改时，可能抛出 `ConcurrentModificationException`。这是**尽力检测**，不是并发安全协议。

### Q13. 删除遍历中的元素应如何写？

使用迭代器的 `remove()`，而不是在普通迭代过程中调用 `map.remove()`：

```java
Iterator<String> it = map.keySet().iterator();
while (it.hasNext()) {
    if (it.next().startsWith("tmp_")) {
        it.remove();
    }
}
```

### Q14. 是否可以将初始容量设成预期元素数量？

不完全等价。构造器 `new HashMap<>(initialCapacity)` 给的是**初始桶容量目标**，不保证能无扩容装下相同数量的 Key（还要考虑负载因子）。

JDK 21 可以使用预期映射数量工厂方法：

```java
Map<Long, String> map = HashMap.newHashMap(1000);
```

默认 0.75 负载因子下，1000 个预期映射对应的实际桶容量通常为 2048。

### Q15. `HashMap` 与 `Hashtable` 有何区别？

`Hashtable` 是较早的同步映射实现，不允许 null Key/Value；`HashMap` 非线程安全、允许 null。现代高并发场景优先评估 `ConcurrentHashMap`，而不是把 `Hashtable` 当作通用高性能方案。

### Q16. `LinkedHashMap` 适合做什么？

使用额外双向链表维护插入顺序，或通过 `accessOrder=true` 维护访问顺序，可作为简单 LRU 缓存基础。完整的并发高吞吐缓存通常还需考虑容量、过期、淘汰、锁和性能，可能采用专用缓存库。

### Q17. 红黑树是否意味着 HashMap 最差情况下必然 O(log n)？

不能无条件这样说。树桶会利用哈希和可比较 Key 帮助定位，但在大量相同 hash、Key 无法有效比较等情况下，搜索可能需要检查多条分支；保守地看，极端情况下仍可能退化到 O(n)。

### Q18. HashMap 是怎么计算桶下标的？

先计算扰动后的哈希，再与 `capacity - 1` 做 `&`，因此容量按 2 的幂组织十分关键。

---

## 六、线程安全与 ConcurrentHashMap

| 维度 | HashMap | ConcurrentHashMap |
|---|---|---|
| 并发安全 | 否 | 支持并发访问与修改 |
| null Key | 允许 | 禁止 |
| null Value | 允许 | 禁止 |
| JDK 8+ 常见技术 | 无整体线程安全保护 | CAS、volatile、桶级同步、协作扩容 |
| 迭代器 | Fail-Fast（尽力检测） | 弱一致性 |
| 场景 | 线程封闭、无需并发修改 | 多线程共享字典、统计与缓存辅助结构 |

**面试重点：** JDK 8+ 的 `ConcurrentHashMap` 不再沿用 JDK 7 的固定 Segment 分段锁方案。不能简单把整个并发 Map 归纳为“给 HashMap 加一把大锁”。

复合读改写操作要特别注意原子性：

```java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
counts.merge("java", 1, Integer::sum); // 对该 Key 的合并更新是线程安全的
```

不应把并发 Map 的独立 `get` 和 `put` 随意组合成一个看似原子的“读取后再更新”操作。

---

## 七、代码题与业务场景

### 场景 1：减少 ArrayList 扩容次数

```java
int expected = 100_000;
List<Long> ids = new ArrayList<>(expected);
for (long i = 0; i < expected; i++) {
    ids.add(i);
}
```

注意：以上还会产生装箱开销；如是性能极敏感的原始数值场景，可进一步评估原始类型数组或专门的原始类型集合。

### 场景 2：正确的 HashMap Key

```java
import java.util.Objects;

public final class UserKey {
    private final long tenantId;
    private final long userId;

    public UserKey(long tenantId, long userId) {
        this.tenantId = tenantId;
        this.userId = userId;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof UserKey other)) return false;
        return tenantId == other.tenantId && userId == other.userId;
    }

    @Override
    public int hashCode() {
        return Objects.hash(tenantId, userId);
    }
}
```

`record` 也很适合作为值对象 Key，例如：

```java
record UserKey(long tenantId, long userId) {}
```

### 场景 3：频繁统计单词次数

单线程：

```java
Map<String, Integer> count = new HashMap<>();
count.merge("java", 1, Integer::sum);
```

并发高频统计可考虑：

```java
ConcurrentHashMap<String, java.util.concurrent.atomic.LongAdder> count =
    new ConcurrentHashMap<>();
count.computeIfAbsent("java", k -> new java.util.concurrent.atomic.LongAdder())
     .increment();
```

要结合统计读一致性、Key 基数、竞争程度和内存成本做选型。

### 场景 4：实现简易 LRU

```java
Map<String, String> lru = new LinkedHashMap<>(16, 0.75f, true) {
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
        return size() > 100;
    }
};
```

此示例**不是线程安全缓存**，也没有过期和缓存击穿防护；生产环境应根据需求选择更完整的缓存方案。

### 场景 5：遍历中的安全删除

```java
Map<String, Integer> map = new HashMap<>();
map.put("tmp_a", 1);
map.put("keep_b", 2);

Iterator<String> iter = map.keySet().iterator();
while (iter.hasNext()) {
    if (iter.next().startsWith("tmp_")) {
        iter.remove();
    }
}
```

---

## 八、时间复杂度及选型表

| 集合 | 按索引读取 | 典型新增 | 典型查找 | 维护顺序 | 并发安全 |
|---|---|---|---|---|---|
| ArrayList | O(1) | 尾插均摊 O(1) | 按值 O(n) | 插入顺序 | 否 |
| LinkedList | O(n) | 首尾 O(1) | O(n) | 插入顺序 | 否 |
| HashMap | 不适用 | 期望 O(1) | 期望 O(1) | 不保证 | 否 |
| LinkedHashMap | 不适用 | 期望 O(1) | 期望 O(1) | 插入/访问顺序 | 否 |
| TreeMap | 不适用 | O(log n) | O(log n) | Key 排序 | 否 |
| ConcurrentHashMap | 不适用 | 典型接近 O(1) | 典型接近 O(1) | 不保证 | 是 |

**选型经验：**

- 绝大多数顺序列表：先考虑 `ArrayList`。
- Key 查找、非共享状态：先考虑 `HashMap`。
- Key 排序：`TreeMap`。
- 可控迭代顺序 / 简单 LRU：`LinkedHashMap`。
- 多线程共享 Map：`ConcurrentHashMap`；注意复合操作的原子性。
- 读多写少、需要快照式迭代的 List：可评估 `CopyOnWriteArrayList`。

---

## 九、面试易错点清单

1. **错：** `new ArrayList<>()` 立即分配 10 个位置。**对：**首次 `add()` 才通常分配 10。
2. **错：** ArrayList 永远精确扩容到 1.5 倍。**对：**这是优先增长策略，还要满足实际需求与边界限制。
3. **错：** `clear()` 会缩容。**对：**清除元素不等于收缩底层数组。
4. **错：** ArrayList 的 O(1) `add` 意味着每次都 O(1)。**对：**尾插是均摊 O(1)，扩容那次为 O(n)。
5. **错：** HashMap 放入第 12 个元素就扩容。**对：**默认 16 容量下第 13 个不同 Key 触发按大小扩容。
6. **错：** HashMap 链表达到 8 一定直接树化。**对：**需要考虑容量至少 64，且注意插入路径的计数细节。
7. **错：** HashMap 扩容每个 Key 都重算 `hashCode()`。**对：**节点保存 hash，可用 `oldCap` 对应位拆分。
8. **错：** HashMap 中 hashCode 一样等于 Key 一样。**对：**还要遵守 equals 语义。
9. **错：** JDK 8 HashMap 消除了全部并发问题。**对：**仍线程不安全。
10. **错：** `get()` 返回 null 就说明 Key 不在。**对：**可能存储了 null Value。
11. **错：** `ConcurrentHashMap` 从 JDK 8 开始仍以 Segment 为核心锁模型。**对：**主要通过 CAS、桶级同步等实现。
12. **错：** `LinkedList` 中间插入总比 ArrayList 快。**对：**若需要按索引先定位，仍有 O(n) 遍历，且缓存局部性可能更差。
13. **错：** HashMap 遍历 O(size)。**对：**典型是 O(capacity + size)。
14. **错：** 红黑树桶意味着无条件最坏 O(log n)。**对：**同哈希且不可比较的特殊 Key 可能仍产生线性级搜索。
15. **错：** `new HashMap<>(1000)` 保证容纳 1000 个 Key 不扩容。**对：**初始容量与预期映射数是不同概念。

---

## 十、60 秒标准回答

### 10.1 ArrayList 扩容机制

> ArrayList 底层是 Object 引用数组。JDK 21 默认无参构造使用空数组，首次添加元素时通常初始化成容量 10。容量不足会调用 grow，根据旧容量的一半作为首选增量，也要满足本次操作的最低容量需求，然后通过 Arrays.copyOf 分配新数组并复制引用。因此触发扩容的单次操作为 O(n)，但连续尾插均摊 O(1)。ArrayList 非线程安全，预知数据规模时可以预设容量减少拷贝与内存分配。

### 10.2 HashMap 扩容机制

> JDK 21 的 HashMap 采用桶数组、链表和红黑树，默认首次容量 16、负载因子 0.75。put 时通过扰动哈希和 `(n-1)&hash` 定位桶；Key 相同则覆盖，不同则插入。新增映射使 size 超过阈值时通常按 2 倍扩容。扩容时依赖 hash 与旧容量对应的二进制位，将节点留在旧桶或放到 `oldIndex + oldCapacity`，减少重新定位成本。若桶内冲突链过长且数组容量至少 64，可以尝试树化，但 HashMap 本身不是线程安全的。

### 10.3 如何选择 HashMap 与 ConcurrentHashMap？

> 非共享或线程封闭数据结构优先 HashMap。多线程共享读写时选择 ConcurrentHashMap；它主要通过 CAS、volatile、桶级锁及协作扩容支持并发，并禁止 null Key/Value。对于计数、条件更新等复合操作，应使用 merge、compute、computeIfAbsent 或适当的原子值对象，而非简单地把 get 和 put 拼成原子操作。

---

## 源码入口（OpenJDK 21）

- [ArrayList.java](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/ArrayList.java)
- [HashMap.java](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/HashMap.java)
- [ConcurrentHashMap.java](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java)

建议源码阅读路线：

```text
ArrayList: add → grow → ArraysSupport.newLength → Arrays.copyOf
HashMap:   put → hash → putVal → treeifyBin → resize → getNode
CHM:       putVal → initTable → CAS / synchronized → transfer
```

> **复习策略**：先掌握数组、哈希表的设计目标，再记住扩容触发条件；最后结合具体源码解释“为什么选择这样的时间与空间权衡”。
