# 容器包与字符串构建器

## `container/list` — 双向链表

通用双向链表。元素持有 `any` 值（没有类型安全）。

### 时间复杂度

| 操作 | 复杂度 | 说明 |
| --- | --- | --- |
| **在头部/尾部插入** | O(1) | `PushFront()`、`PushBack()` |
| **删除头部/尾部** | O(1) | `RemoveFront()`、`RemoveBack()` |
| **在任意位置插入** | O(1) | 只要你持有元素引用（`*Element`） |
| **在任意位置删除** | O(1) | 只要你持有元素引用 |
| **按索引访问** | O(n) | 必须沿链遍历——没有随机访问 |
| **查找值** | O(n) | 需要线性扫描 |

### 何时使用

- LRU 缓存实现（O(1) move-to-front）
- 需要频繁在任意位置插入/删除的有序集合
- 需要在插入后仍然有效的稳定迭代器时

### 何时不该使用

由于缓存局部性更好，slice 在大多数场景下都比链表快。如果你只是在两端追加/删除，请用 slice 或 deque。如果你需要按索引 O(1) 随机访问，也不要用链表。

### 使用场景

- LRU 缓存实现（借助元素引用实现 O(1) move-to-front）
- 频繁任意插入/删除的有序任务队列（当修改很频繁时）
- 具有稳定元素引用的撤销/重做栈
- 需要在两端频繁增删元素的滑动窗口算法

## `container/heap` — 优先队列

基于接口的最小堆。你需要提供一个实现 `heap.Interface` 的类型（它嵌入了 `sort.Interface`，再加上 `Push`/`Pop`）。

### 时间复杂度

| 操作 | 复杂度 | 说明 |
| --- | --- | --- |
| **heap.Push** | O(log n) | 追加并向上调整 |
| **heap.Pop** | O(log n) | 删除根节点，将最后一个移到根并向下调整 |
| **heap.Init** | O(n) | 在线性时间内从无序 slice 构建堆 |
| **heap.Fix** | O(log n) | 优先级变化后重新堆化 |
| **Peek（访问根）** | O(1) | 直接访问 `pq[0]` |
| **查找值** | O(n) | 没有索引查找——必须扫描所有项 |

### 空间复杂度

O(n)——所有项都存放在底层 slice 中。堆是基于数组的结构，而不是指针树。

### 使用场景

- 任务调度（出队最高优先级任务）
- Dijkstra 算法（反复弹出距离最小的节点）
- Huffman 编码（反复弹出频率最小的两个节点）
- 事件处理（按时间顺序处理事件）
- A\* 寻路（扩展 f-cost 最低的节点）
- 负载均衡（处理负载最低服务器上的请求）

## `container/ring` — 环形缓冲区

固定大小的环形链表。适用于滚动窗口和轮询调度。

```go
// Rolling average of last 5 values
r := ring.New(5)
for _, v := range values {
    r.Value = v
    r = r.Next()
}

sum := 0.0
r.Do(func(v any) {
    if v != nil {
        sum += v.(float64)
    }
})
avg := sum / float64(r.Len())
```

## `bufio` — 缓冲 I/O

`bufio` 通过内部缓冲区包装 `io.Reader` 和 `io.Writer`，从而减少频繁小块读写带来的系统调用开销。默认 4096 字节缓冲区可使用 `NewReader()` / `NewWriter()`，需要自定义大小时则使用 `NewReaderSize()` / `NewWriterSize()`。

**bufio.Reader & Writer：** 写入器需要显式调用 `Flush()`——缓冲数据只有在 flush 或缓冲区满时才会写出。务必 `defer w.Flush()` 以避免数据丢失。

**bufio.Scanner：** 使用 `scanner.Scan()` 和 `scanner.Text()` 可以方便地逐行读取。默认最大 token 大小是 64 KB；对于更长的行，请调用 `scanner.Buffer()` 提高上限。

## strings.Builder vs bytes.Buffer

**strings.Builder：** 针对字符串构建做了优化。`String()` 会直接返回累计字符串而不拷贝。用于拼接字符串片段。`Reset()` 会丢弃缓冲区。

**bytes.Buffer：** 同时实现了 `io.Reader` 和 `io.Writer`。用于 I/O 操作、编码/解码，或需要同时读写的场景。`Reset()` 会复用已分配的内存。

**字符串拼接选 Builder，I/O 操作或需要在池中复用缓冲区时选 Buffer。**
