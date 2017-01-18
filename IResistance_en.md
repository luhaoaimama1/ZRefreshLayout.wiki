IResistance:Slide the mapping
### interface
```
public interface IResistance {
    /**
     * Global change configuration
     */
    IResistance clone_();

    /**
     *
     * @param headerHeight
     * @param offset  A positive number
     * @return
     */
    int getOffSetYMapValue(int headerHeight,int offset);
}
```
>If you don't set IResistance without map, this is how much is how much ~

### Sliding location mapping: half of the slide

For exmaple:
```
public class DampingHalf implements IResistance {

    @Override
    public IResistance clone_() {
        DampingHalf clone_ = new DampingHalf();
        return clone_;
    }
    @Override
    public int getOffSetYMapValue(int headerHeight, int offset) {
        return offset/2;
    }
}
```

### Sliding position mapping: to head height is not drop down

For exmaple:
```
public class DampingHalfToHead implements IResistance {

    @Override
    public IResistance clone_() {
        DampingHalfToHead clone_ = new DampingHalfToHead();
        return clone_;
    }

    @Override
    public int getOffSetYMapValue(int headerHeight, int offset) {
        return offset / 2 <= headerHeight ? offset / 2 : headerHeight;
    }
}
```

