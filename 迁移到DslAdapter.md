这篇文章将引导您从传统的RecyclerView.Adapter迁移到DslAdapter。

# 开始之前，一些可能的问题

**我熟悉的方法去哪了？**

RecyclerView.Adapter中的`onCreateViewHolder`和`onBindViewHolder`由`DslAdapterItem`完成，`getItemCount`则由Adapter自行处理。

# 设置Adapter

DslAdapter本身可以直接设置给RecyclerView使用。

首先创建DslAdapter对象，并将其设置到recyclerview上

`recyclerview.adapter = DslAdapter()`

