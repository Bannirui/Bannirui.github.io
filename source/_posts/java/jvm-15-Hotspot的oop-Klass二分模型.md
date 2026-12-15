---
title: jvm-15-Hotspot的oop-Klass二分模型
category_bar: true
categories: jvm
date: 2026-10-03 00:36:01
---

HotSpot采用oop-Klass模型表示Java的对象，oop指向对象，Klass表示对象的具体类型

为了不想每个对象都含有vtable，就把对象模型一拆为二

- oop中不包含任何虚函数，自然就没有了虚函数表，oop就是oopDesc实例，描述的是java对象的对象头
- Klass中含有虚函数表，进行方法的分发 {%post_link java/jvm-09-Java类的表示Klass%}

## 1 对象头oopDesc

Java对象用oop表示，在Java创建对象的时候创建

在Java应用程序运行过程中每创建一个Java对象，在Hotspot VM内部都会创建一个oop实例来表示Java对象

```cpp
// header=mark+klass 占16字节
class oopDesc {
  friend class VMStructs;
  friend class JVMCIVMStructs;
 private:
  // 占8字节
  volatile markWord _mark;
  union _metadata {
    // 占8字节
    Klass*      _klass;
    narrowKlass _compressed_klass;
  } _metadata;
```

整个oopDesc就两个重要的东西`mark`和`metadata`，mark下面会讲，metadata就是之前的klass

因此，对于java对象而言，内存布局也就徐徐展开了

- header里面的mark用一个字的内存记录一些重要信息
- header里面的metadata就是klass负责知道有哪些字段以及这些字段的相对偏移
- 在header后面铺开的内存就是真正字段对应的值是多少

## 2 MarkWord

通过1个字表示java对象的头信息，表示的信息包括

- 哈希码
- GC分代年龄
- 偏向锁标记
- 线程持有的锁
- 偏向线程id
- 偏向时间戳

java对象在不同的锁状态下的MarkWord各个位的含义

![](./jvm-15-Hotspot的oop-Klass二分模型/1797321781.png)

## 3 java对象的内存布局

![](./jvm-15-Hotspot的oop-Klass二分模型/1797322004.png)

java数组对象跟java对象的内存布局唯一不同就是数组对象的对象头中还会存储数组的长度