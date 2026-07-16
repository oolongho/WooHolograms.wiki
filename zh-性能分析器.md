# 性能分析器

内置轻量 Profiler，默认禁用，按需开启：

```
/wh profiler on       # 启用
/wh profiler          # 查看报告
/wh profiler reset    # 重置数据
/wh profiler off      # 禁用
```

报告按总耗时降序显示各模块的平均耗时和调用次数，帮助定位性能瓶颈。
