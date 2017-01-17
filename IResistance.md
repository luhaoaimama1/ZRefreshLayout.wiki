### 接口
```
public interface IResistance {
    /**
     * 全局更换头的配置
     * 主要是为了复制头部对象，复制想要复制的属性
     * 注意:返回null时候，默认就是没有映射了
     */
    IResistance clone_();

    /**
     *
     * @param headerHeight
     * @param offset  是>0的值
     * @return
     */
    int getOffSetYMapValue(int headerHeight,int offset);
}
```
>如果不设置IResistance 这没有映射,既滑动多少就多少~

### 滑动位置映射:滑动的一半

For exmaple:
```
public class Damping implements IResistance {
    @Override
    public IResistance clone_() {
        Damping clone_ = new Damping();
        return clone_;
    }
    @Override
    public int getOffSetYMapValue(int headerHeight, int offset) {
        return offset/2;
    }
}
```

### 滑动位置映射:滑动到头部高度则不可下拉

For exmaple:
```
public class Damping2Head implements IResistance {

    @Override
    public IResistance clone_() {
        Damping2Head clone_ = new Damping2Head();
        return clone_;
    }

    @Override
    public int getOffSetYMapValue(int headerHeight, int offset) {
        return offset / 2 <= headerHeight ? offset / 2 : headerHeight;
    }
}
```

