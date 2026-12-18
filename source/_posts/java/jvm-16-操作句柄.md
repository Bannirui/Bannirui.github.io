---
title: jvm-16-操作句柄
category_bar: true
categories: jvm
date: 2026-12-18 22:55:46
---

## 1 Handle怎么封装oop的

```cpp
class Handle {
 private:
  // 对oop的封装
  oop* _handle;

 protected:
  // 拿到封装的oop
  oop     obj() const                            { return _handle == nullptr ? (oop)nullptr : *_handle; }
  oop     non_null_obj() const                   { assert(_handle != nullptr, "resolving null handle"); return *_handle; }

 public:
  // Constructors
  Handle()                                       { _handle = nullptr; }
  inline Handle(Thread* thread, oop obj);

  // General access
  // 重载运算符获取oop
  oop     operator () () const                   { return obj(); }
  oop     operator -> () const                   { return non_null_obj(); }
```

## 2 Handle的分配

```cpp
inline Handle::Handle(Thread* thread, oop obj) {
  assert(thread == Thread::current(), "sanity check");
  if (obj == nullptr) {
    _handle = nullptr;
  } else {
    // Handle被分配在本地线程的HandleArea中 在GC的时候只需要扫描每个线程的HandleArea就能找到所有的Handle 进而找到所有引用的活跃对象
    _handle = thread->handle_area()->allocate_handle(obj);
  }
}
```

## 3 内存示意图

![](./jvm-16-操作句柄/1797606515.png)