### 全局配置 
```
          Config.build()
                .setHeader(new MeterialHead())
                .setFooter(new MeterialFooter())
                .setResistance(new Damping())
                .writeLog(true)
                .perform();
```

>Tip:这里new MeterialHead()的实例 可以随便set get参数；

### 原理
通过头部举例，我通过设置static全局头部,然后IHeader.clone_方法**复制一个实例**到**ZRefreshLayout的初始化**中；
>Tips:如果clone_方法不写既返回null。这头部或者底部view为默认:sinaHeader与loadFooter

For exmaple:
```
       WaveHead waveHead=new WaveHead();
        waveHead.setResourceId(R.drawable.aaaaaaaaaaaab);
        Config.build()
                .setHeader(waveHead)
                .setFooter(new MeterialFooter())
                .setResistance(new Damping2Head8per())
                .writeLog(true)
                .perform();
```
WaveHead 类中clone_()方法:
```
   @Override
    public IHeaderView clone_() {
        WaveHead clone = new WaveHead();
        clone.resourceId = resourceId;
        return clone;
    }

```

