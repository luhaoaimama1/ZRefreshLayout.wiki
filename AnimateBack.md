AnimateBack:回滚状态的枚举
>对应各种 smoothScrollTo_(int dy) 回滚方法

```
public enum AnimateBack {
    None,//未回弹 初始状态
    DisRefreshAble_Back,//未达到刷新 直接回弹0
    Auto_Refresh,//自动刷新 滚动到头部高度
    RefreshAble_Back,//回弹后可刷新
    Complete_Back;//完成刷新后回弹
}
```

