# API 参考

`samber/lo` 的完整函数目录，按领域组织。

获取最新的函数签名，请查看 [pkg.go.dev/github.com/samber/lo](https://pkg.go.dev/github.com/samber/lo) 或使用 Context7。

## 切片转换

| 函数 | 描述 |
| --- | --- |
| `lo.Map(s, fn)` | 转换每个元素。`fn(item T, index int) R` |
| `lo.MapErr(s, fn)` | 带错误的 Map — 遇到首个错误时停止 |
| `lo.UniqMap(s, fn)` | Map + 去重结果，一次遍历完成 |
| `lo.Filter(s, fn)` | 保留谓词返回 true 的元素 |
| `lo.FilterErr(s, fn)` | 带错误传播的 Filter |
| `lo.Reject(s, fn)` | 移除谓词返回 true 的元素（Filter 的逆操作） |
| `lo.RejectMap(s, fn)` | Reject + map，一次遍历完成 |
| `lo.FilterReject(s, fn)` | 拆分为 `(匹配, 不匹配)` 两个切片 |
| `lo.FlatMap(s, fn)` | Map 后展平一层 |
| `lo.FlatMapErr(s, fn)` | 带错误传播的 FlatMap |
| `lo.FilterMap(s, fn)` | 组合 filter + map，一次遍历完成。`fn` 返回 `(R, bool)` |
| `lo.Reduce(s, fn, init)` | 从左向左折叠到累加器 |
| `lo.ReduceRight(s, fn, init)` | 从右向左折叠到累加器 |
| `lo.ForEach(s, fn)` | 迭代并产生副作用 |
| `lo.ForEachWhile(s, fn)` | 迭代直到 `fn` 返回 false |
| `lo.Times(n, fn)` | 调用 `fn(index)` n 次，收集结果 |
| `lo.Chunk(s, size)` | 拆分为大小为 `size` 的批次 |
| `lo.Window(s, size)` | 在切片上滑动大小为 `size` 的窗口 |
| `lo.Sliding(s, size)` | 滑动窗口（重叠），Window 的别名 |
| `lo.Flatten(s)` | 展平 `[][]T` → `[]T`（一层） |
| `lo.Concat(slices...)` | 连接多个切片 |
| `lo.Interleave(slices...)` | 交错来自多个切片的元素 |
| `lo.Repeat(n, val)` | 创建包含 `n` 个 `val` 副本的切片 |
| `lo.RepeatBy(n, fn)` | 创建包含 `n` 个 `fn(index)` 值的切片 |
| `lo.Splice(s, i, elements...)` | 在索引处插入元素 |
| `lo.Fill(s, val)` | 用值填充切片（返回新切片） |
| `lo.Reverse(s)` | 反转顺序（返回新切片） |
| `lo.Shuffle(s)` | 随机打乱（返回新切片） |
| `lo.Clone(s)` | 切片的浅拷贝 |

### 切片到映射的转换

| 函数 | 描述 |
| --- | --- |
| `lo.KeyBy(s, fn)` | 通过键提取器将切片转为映射。`fn(T) K` |
| `lo.Keyify(s, fn)` | KeyBy 的别名 |
| `lo.SliceToMap(s, fn)` | 切片到映射。`fn(T) (K, V)` |
| `lo.Associate(s, fn)` | SliceToMap 的别名 |
| `lo.FilterSliceToMap(s, fn)` | Filter + 切片到映射。`fn(T) (K, V, bool)` |
| `lo.GroupBy(s, fn)` | 按键函数分组为 `map[K][]V` |
| `lo.GroupByMap(s, fn)` | GroupBy 并带转换，返回 `map[K]R` |

### 错误变体

大多数转换函数都有 `Err` 后缀版本：`MapErr`、`FlatMapErr`、`FilterErr`、`ReduceErr`、`ReduceRightErr`、`ForEachErr`、`GroupByErr`、`UniqByErr` 等。这些函数在遇到首个错误时停止处理，返回 `(result, error)`。

## 切片查询

| 函数 | 描述 |
| --- | --- |
| `lo.Find(s, fn)` | 首个匹配谓词的元素。返回 `(T, bool)` |
| `lo.FindOrElse(s, fallback, fn)` | 首个匹配项或回退值 |
| `lo.FindIndexOf(s, fn)` | 首个匹配项及其索引。返回 `(T, int, bool)` |
| `lo.FindLastIndexOf(s, fn)` | 最后一个匹配项及其索引 |
| `lo.FindKey(m, val)` | 在映射中按值查找键 |
| `lo.FindKeyBy(m, fn)` | 在映射中按谓词查找键 |
| `lo.IndexOf(s, val)` | 首次出现的索引（未找到返回 -1） |
| `lo.LastIndexOf(s, val)` | 最后一次出现的索引 |
| `lo.Contains(s, val)` | 切片是否包含值。注意：优先使用 `slices.Contains`（标准库 Go 1.21+） |
| `lo.ContainsBy(s, fn)` | 是否有任何元素匹配谓词 |
| `lo.Every(s, subset)` | 子集的所有元素是否都在 s 中 |
| `lo.EveryBy(s, fn)` | 是否所有元素都匹配谓词 |
| `lo.Some(s, subset)` | 子集中是否有任何元素在 s 中 |
| `lo.SomeBy(s, fn)` | 是否有任何元素匹配谓词 |
| `lo.None(s, subset)` | 子集中是否没有元素在 s 中 |
| `lo.NoneBy(s, fn)` | 是否没有元素匹配谓词 |
| `lo.Count(s, val)` | 计算值出现的次数 |
| `lo.CountBy(s, fn)` | 计算匹配谓词的元素数量 |
| `lo.CountValues(s)` | 频率映射 `map[T]int` |
| `lo.CountValuesBy(s, fn)` | 按键函数的频率映射 |
| `lo.Min(s)` / `lo.Max(s)` | 可比较切片的最小/最大值 |
| `lo.MinBy(s, fn)` / `lo.MaxBy(s, fn)` | 按比较函数的最小/最大值 |
| `lo.MinIndex(s)` / `lo.MaxIndex(s)` | 最小/最大元素的索引 |
| `lo.MinIndexBy(s, fn)` / `lo.MaxIndexBy(s, fn)` | 按比较的最小/最大索引 |
| `lo.Earliest(vals...)` | 最早的 `time.Time` 值 |
| `lo.EarliestBy(s, fn)` | 按提取函数的最早值 |
| `lo.Latest(vals...)` | 最晚的 `time.Time` 值 |
| `lo.LatestBy(s, fn)` | 按提取函数的最晚值 |
| `lo.First(s)` / `lo.Last(s)` | 首个/最后一个元素。返回 `(T, bool)` |
| `lo.FirstOr(s, fallback)` | 首个元素或回退值 |
| `lo.FirstOrEmpty(s)` | 首个元素或零值 |
| `lo.LastOr(s, fallback)` | 最后一个元素或回退值 |
| `lo.LastOrEmpty(s)` | 最后一个元素或零值 |
| `lo.Nth(s, n)` | 索引 n 处的元素（支持负数）。返回 `(T, error)` |
| `lo.NthOr(s, n, fallback)` | 第 n 个元素或回退值 |
| `lo.NthOrEmpty(s, n)` | 第 n 个元素或零值 |
| `lo.Sample(s)` | 随机元素 |
| `lo.SampleBy(s, fn)` | 匹配谓词的随机元素 |
| `lo.Samples(s, n)` | n 个随机元素 |
| `lo.SamplesBy(s, n, fn)` | 匹配谓词的 n 个随机元素 |
| `lo.IsSorted(s)` / `lo.IsSortedBy(s, fn)` | 检查切片是否已排序 |
| `lo.HasPrefix(s, prefix)` | 切片是否以前缀元素开始 |
| `lo.HasSuffix(s, suffix)` | 切片是否以后缀元素结束 |

## 切片集合操作

| 函数 | 描述 |
| --- | --- |
| `lo.Uniq(s)` | 去除重复项（保留首次出现） |
| `lo.UniqBy(s, fn)` | 按键函数去除重复项 |
| `lo.PartitionBy(s, fn)` | 拆分为具有相同键的连续元素组 |
| `lo.Compact(s)` | 移除零值元素 |
| `lo.Without(s, vals...)` | 移除特定值 |
| `lo.WithoutBy(s, fn)` | 移除匹配谓词的元素 |
| `lo.WithoutEmpty(s)` | 移除零值元素（Compact 的别名） |
| `lo.WithoutNth(s, indices...)` | 移除特定索引处的元素 |
| `lo.Union(slices...)` | 合并切片，去除重复项 |
| `lo.Intersect(a, b)` | 两个切片中都存在的元素 |
| `lo.IntersectBy(a, b, fn)` | 按键函数的交集 |
| `lo.Difference(a, b)` | 在 a 中但不在 b 中的元素 |
| `lo.Replace(s, old, new, n)` | 替换前 n 次出现 |
| `lo.ReplaceAll(s, old, new)` | 替换所有出现 |
| `lo.FindDuplicates(s)` | 出现超过一次的元素 |
| `lo.FindDuplicatesBy(s, fn)` | 按键函数的重复项 |
| `lo.FindUniques(s)` | 恰好出现一次的元素 |
| `lo.FindUniquesBy(s, fn)` | 按键函数的唯一元素 |
| `lo.ElementsMatch(a, b)` | 是否包含相同元素（不考虑顺序） |
| `lo.ElementsMatchBy(a, b, fn)` | 按比较函数的 ElementsMatch |
| `lo.Subset(s, offset, length)` | 从偏移量开始、指定长度的子切片 |
| `lo.Slice(s, start, end)` | 边界子切片（安全，不 panic） |

### 切片裁剪

| 函数 | 描述 |
| --- | --- |
| `lo.Take(s, n)` | 前 n 个元素 |
| `lo.TakeWhile(s, fn)` | 当谓词为 true 时获取 |
| `lo.TakeFilter(s, n, fn)` | 获取前 n 个匹配谓词的元素 |
| `lo.Drop(s, n)` | 跳过前 n 个元素 |
| `lo.DropRight(s, n)` | 跳过最后 n 个元素 |
| `lo.DropWhile(s, fn)` | 当谓词为 true 时丢弃 |
| `lo.DropRightWhile(s, fn)` | 从右侧当谓词为 true 时丢弃 |
| `lo.DropByIndex(s, indices...)` | 丢弃特定索引处的元素 |
| `lo.Cut(s, start, end)` | 移除 start 和 end 之间的元素 |
| `lo.CutPrefix(s, prefix)` | 从切片移除前缀 |
| `lo.CutSuffix(s, suffix)` | 从切片移除后缀 |
| `lo.Trim(s, fn)` | 当谓词为 true 时裁剪两端 |
| `lo.TrimLeft(s, fn)` | 当谓词为 true 时裁剪左侧 |
| `lo.TrimRight(s, fn)` | 当谓词为 true 时裁剪右侧 |
| `lo.TrimPrefix(s, prefix)` | 移除精确的前缀元素 |
| `lo.TrimSuffix(s, suffix)` | 移除精确的后缀元素 |

## 映射操作

| 函数 | 描述 |
| --- | --- |
| `lo.Keys(m)` | 所有键。注意：优先使用 `maps.Keys`（标准库 Go 1.21+） |
| `lo.UniqKeys(m)` | 唯一的键（适用于多映射） |
| `lo.Values(m)` | 所有值 |
| `lo.UniqValues(m)` | 唯一的值 |
| `lo.HasKey(m, key)` | 键是否存在 |
| `lo.ValueOr(m, key, fallback)` | 值或键缺失时的回退值 |
| `lo.PickBy(m, fn)` | 保留谓词为 true 的条目 |
| `lo.PickByKeys(m, keys)` | 仅保留指定的键 |
| `lo.PickByValues(m, vals)` | 仅保留指定的值 |
| `lo.OmitBy(m, fn)` | 移除谓词为 true 的条目 |
| `lo.OmitByKeys(m, keys)` | 移除指定的键 |
| `lo.OmitByValues(m, vals)` | 移除指定的值 |
| `lo.FilterKeys(m, fn)` | 保留键匹配谓词的条目 |
| `lo.FilterValues(m, fn)` | 保值匹配谓词的条目 |
| `lo.MapKeys(m, fn)` | 转换键 |
| `lo.MapValues(m, fn)` | 转换值 |
| `lo.MapEntries(m, fn)` | 同时转换键和值 |
| `lo.MapToSlice(m, fn)` | 将映射条目转为切片 |
| `lo.FilterMapToSlice(m, fn)` | Filter + map-to-slice，一次遍历完成 |
| `lo.Entries(m)` / `lo.ToPairs(m)` | 映射 → `[]lo.Entry[K,V]` |
| `lo.FromEntries(entries)` / `lo.FromPairs(pairs)` | `[]lo.Entry` → 映射 |
| `lo.Invert(m)` | 交换键和值 |
| `lo.Assign(maps...)` | 合并映射（后者胜出） |
| `lo.ChunkEntries(m, size)` | 将映射拆分为大小为 `size` 的条目块 |

## 字符串操作

| 函数 | 描述 |
| --- | --- |
| `lo.Substring(s, offset, length)` | 安全子串（感知 rune） |
| `lo.ChunkString(s, size)` | 将字符串拆为块 |
| `lo.RuneLength(s)` | 计算 rune 数量（非字节） |
| `lo.PascalCase(s)` | `"hello world"` → `"HelloWorld"` |
| `lo.CamelCase(s)` | `"hello world"` → `"helloWorld"` |
| `lo.KebabCase(s)` | `"hello world"` → `"hello-world"` |
| `lo.SnakeCase(s)` | `"hello world"` → `"hello_world"` |
| `lo.Words(s)` | 拆分为单词 |
| `lo.Capitalize(s)` | 首字母大写 |
| `lo.Ellipsis(s, maxLen)` | 用 `…` 截断 |
| `lo.RandomString(n, charset)` | 生成随机字符串 |

## 数学与比较

| 函数 | 描述 |
| --- | --- |
| `lo.Range(n)` | `[0, 1, ..., n-1]` |
| `lo.RangeFrom(start, n)` | `[start, start+1, ..., start+n-1]` |
| `lo.RangeWithSteps(start, end, step)` | 自定义步长范围 |
| `lo.Clamp(val, min, max)` | 将值约束到范围内 |
| `lo.Sum(s)` | 数值切片的和 |
| `lo.SumBy(s, fn)` | 按提取函数求和 |
| `lo.Product(s)` / `lo.ProductBy(s, fn)` | 元素的积 |
| `lo.Mean(s)` / `lo.MeanBy(s, fn)` | 算术平均值 |
| `lo.Mode(s)` | 最频繁的元素 |

### 条件表达式

| 函数 | 描述 |
| --- | --- |
| `lo.Ternary(cond, a, b)` | 内联 if/else（两个值都会被求值） |
| `lo.TernaryF(cond, fnA, fnB)` | 惰性三元（仅求值胜出的分支） |
| `lo.If(cond, val).ElseIf(cond2, val2).Else(val3)` | 链式条件表达式 |
| `lo.IfF(cond, fn).ElseIfF(cond2, fn2).ElseF(fn3)` | 带惰性求值的链式条件表达式 |
| `lo.Switch[R](val).Case(v1, r1).Case(v2, r2).Default(r3)` | 模式匹配 |

## 元组

| 函数 | 描述 |
| --- | --- |
| `lo.T2(a, b)` ... `lo.T9(...)` | 从值创建元组 |
| `lo.Unpack2(t)` ... `lo.Unpack9(t)` | 将元组解构为值 |
| `lo.Zip2(a, b)` ... `lo.Zip9(...)` | 配对多个切片的元素 |
| `lo.ZipBy2(a, b, fn)` ... `lo.ZipBy9(...)` | 带自定义合并函数的 Zip |
| `lo.Unzip2(pairs)` ... `lo.Unzip9(...)` | 将配对拆回切片 |
| `lo.UnzipBy2(s, fn)` ... `lo.UnzipBy9(...)` | 带自定义拆分函数的 Unzip |
| `lo.CrossJoin2(a, b)` ... `lo.CrossJoin9(...)` | 切片的笛卡尔积 |
| `lo.CrossJoinBy2(a, b, fn)` ... `lo.CrossJoinBy9(...)` | 带转换的笛卡尔积 |

## 通道操作

| 函数 | 描述 |
| --- | --- |
| `lo.ChannelDispatcher(ch, count, strategy)` | 扇出到多个通道。策略：`RoundRobin`、`Random`、`WeightedRandom`、`First`、`Least`、`Most` |
| `lo.SliceToChannel(bufSize, s)` | 将切片转为带缓冲的通道 |
| `lo.ChannelToSlice(ch)` | 将通道收集为切片 |
| `lo.Generator(bufSize, fn)` | 从生成器函数创建通道 |
| `lo.Buffer(ch, size)` | 缓冲通道输出 |
| `lo.BufferWithContext(ctx, ch, size)` | 带上下文取消的缓冲 |
| `lo.BufferWithTimeout(ch, size, timeout)` | 带超时的缓冲 |
| `lo.FanIn(channels...)` | 将多个通道合并为一个 |
| `lo.FanOut(ch, count)` | 将通道复制给多个消费者 |

## 并发辅助函数

| 函数 | 描述 |
| --- | --- |
| `lo.Async(fn)` | 在协程中运行函数，返回结果的通道 |
| `lo.Async0` ... `lo.Async6` | 带元组返回的 Async |
| `lo.Attempt(maxRetries, fn)` | 重试直到成功或达到最大重试次数 |
| `lo.AttemptWithDelay(max, delay, fn)` | 重试，尝试之间有固定延迟 |
| `lo.AttemptWhile(fn)` | 当谓词返回 true 时重试 |
| `lo.AttemptWhileWithDelay(delay, fn)` | AttemptWhile，尝试之间有延迟 |
| `lo.Debounce(duration, fn)` | 防抖 — 在安静期后执行。返回 `(func(), func())`（触发器、取消） |
| `lo.DebounceBy(duration, fn)` | 按键防抖 — 每个键独立防抖 |
| `lo.Throttle(duration, fn)` | 节流 — 每个持续时间最多执行一次 |
| `lo.ThrottleWithCount(duration, count, fn)` | 节流，允许每个持续时间执行 N 次 |
| `lo.ThrottleBy(duration, fn)` | 按键节流 — 每个键独立节流 |
| `lo.ThrottleByWithCount(duration, count, fn)` | 带计数的 ThrottleBy |
| `lo.WaitFor(fn, timeout, heartbeat)` | 轮询直到条件满足或超时 |
| `lo.WaitForWithContext(ctx, fn, ...)` | 带上下文取消的 WaitFor |
| `lo.Synchronize(mutexes...)` | 创建同步包装器。基于 `sync.Locker` |
| `lo.Transaction(fn)` | 执行函数，出错时回滚 |

## 类型操作

| 函数 | 描述 |
| --- | --- |
| `lo.ToPtr(v)` | 值转指针（`&v`） |
| `lo.Nil[T]()` | 类型化的 nil 指针 |
| `lo.EmptyableToPtr(v)` | 值转指针，零值变为 nil |
| `lo.FromPtr(p)` | 指针转值（nil 时为零值） |
| `lo.FromPtrOr(p, fallback)` | 指针转值，带回退值 |
| `lo.ToSlicePtr(s)` | `[]T` → `[]*T` |
| `lo.FromSlicePtr(s)` | `[]*T` → `[]T`（nil 变为零值） |
| `lo.FromSlicePtrOr(s, fallback)` | `[]*T` → `[]T`，nil 时使用回退值 |
| `lo.ToAnySlice(s)` | `[]T` → `[]any` |
| `lo.FromAnySlice[T](s)` | `[]any` → `([]T, bool)` |
| `lo.IsNil(v)` | nil 安全检查（处理 interface nil） |
| `lo.IsNotNil(v)` | IsNil 的逆操作 |
| `lo.Empty[T]()` | 类型 T 的零值 |
| `lo.IsEmpty(v)` | 是否为零值 |
| `lo.IsNotEmpty(v)` | 是否非零值 |
| `lo.Coalesce(vals...)` | 首个非零值 |
| `lo.CoalesceOrEmpty(vals...)` | 首个非零值或零值 |
| `lo.CoalesceSlice(slices...)` | 首个非空切片 |
| `lo.CoalesceSliceOrEmpty(slices...)` | 首个非空切片或空 |
| `lo.CoalesceMap(maps...)` | 首个非空映射 |
| `lo.CoalesceMapOrEmpty(maps...)` | 首个非空映射或空 |

## 函数辅助

| 函数 | 描述 |
| --- | --- |
| `lo.Partial(fn, arg)` | 偏函数应用 — 绑定第一个参数 |
| `lo.Partial2(fn, arg)` ... `lo.Partial5(fn, arg)` | 2-5 个参数的偏函数 |

## 持续时间辅助

| 函数 | 描述 |
| --- | --- |
| `lo.Duration(fn)` | 测量执行时间。返回 `time.Duration` |
| `lo.Duration0(fn)` ... `lo.Duration10(fn)` | 带 0-10 个返回值的 Duration — 返回 `(time.Duration, ...)` |

## 错误辅助

| 函数 | 描述 |
| --- | --- |
| `lo.Must(val, err)` | 如果 err != nil 则 panic，返回 val。仅在测试/init 中使用 |
| `lo.Must0(err)` ... `lo.Must6(...)` | 带 0-6 个返回值的 Must |
| `lo.Try(fn)` | 运行 fn，如果没有 panic 则返回 true |
| `lo.Try1(fn)` ... `lo.Try6(fn)` | 带 1-6 个返回值的 Try |
| `lo.TryOr(fn, fallback)` | 运行 fn，panic 时返回回退值 |
| `lo.TryOr1(fn, fallback)` ... `lo.TryOr6(...)` | 带 1-6 个返回值的 TryOr |
| `lo.TryCatch(fn, catchFn)` | Try 带捕获处理器 |
| `lo.TryWithErrorValue(fn)` | Try 返回恢复的错误值 |
| `lo.TryCatchWithErrorValue(fn, catchFn)` | 带错误值的 TryCatch |
| `lo.Validate(conditions...)` | 返回条件列表中的首个错误 |
| `lo.ErrorsAs[T](err)` | `errors.As` 的泛型包装 |
| `lo.Assert[T](v)` | 类型断言，带 panic 消息 |
| `lo.Assertf[T](v, format, args...)` | 类型断言，带格式化的 panic 消息 |
