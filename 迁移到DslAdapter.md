这篇文章将引导您从传统的RecyclerView.Adapter迁移到DslAdapter。

# 开始之前

**我熟悉的方法去哪了？**

RecyclerView.Adapter中的`onCreateViewHolder`和`onBindViewHolder`迁移到了`DslAdapterItem`中，`getItemCount`则由Adapter自行处理。

# 设置Adapter

DslAdapter本身可以直接设置给RecyclerView使用。

首先创建DslAdapter对象，并将其设置到recyclerview上

`recyclerview.adapter = DslAdapter()`

# 创建Item
首先创建一个item对象
```kotlin
val item = DslAdapterItem()
```
接下来，将`onCreateViewHolder`和`onBindViewHolder`两个方法迁移`DslAdapterItem`中

下面是一个典型的`onCreateViewHolde`方法

```java
@Override
    public RecyclerHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(mContext).inflate(R.layout.your_layout, parent, false);
        return new RecyclerHolder(view);
    }
```
这是DslAdapterItem的写法

```kotlin
item.itemLayoutId = R.layout.your_layout
```

接下来重写itemBind方法，DslAdapter的写法如下：

```kotlin
item.itemBindOverride= {        
        itemHolder: DslViewHolder, //RecyclerView.ViewHolder的子类
        itemPosition: Int,
        adapterItem: DslAdapterItem,
        payloads: List<Any> ->
    //在这里进行数据绑定工作
}
```
第一个参数是一个DslViewHolder，它是ViewHolder的子类，你可以直接把他当作普通ViewHolder来使用，其他的方法参见这里（还没写，这里加一个DslViewHolder的链接）

