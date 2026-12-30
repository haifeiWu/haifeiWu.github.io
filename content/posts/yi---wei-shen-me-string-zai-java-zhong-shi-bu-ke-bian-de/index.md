---
categories: ["Java"]
title: "[译] 为什么 String 在 Java 中是不可变的"
date: "2019-07-08T00:00:00+08:00"
tags: ["Java", "JVM", "源码"]
summary: "String 在 Java 中是不可变的。不可变类只是一个无法修改其实例的类。创建实例时，将初始化实例中的所有信息，并且无法修改信息。不可变类有许多优点。本文总结了为什么 String 设计为不可变的。这篇文章从内存，同步和数据结"
---

> 📌 本文原发布于代码星冰乐：[[译] 为什么 String 在 Java 中是不可变的](https://changhuin.github.io/article/2019/496a/)

在 Java 中，String 是不可变（immutable）的。所谓不可变类，是指实例一旦创建，内部的所有状态信息就已初始化完毕，之后无法再被修改。这种设计有很多好处。本文从内存开销、线程同步和数据结构三个角度，梳理了<a href="https://www.programcreek.com/2009/02/diagram-to-show-java-strings-immutability/" target="_blank" rel="noopener">为什么 String 要设计成不可变类</a>。

## 1. 字符串池

字符串常量池（String intern pool）是方法区里的一块特殊存储区域。创建字符串字面量时，如果池中已经存在内容相同的字符串，JVM 会直接返回已有字符串的引用，而不会重复创建新对象。

比如下面这两行代码，实际只会在堆内存中创建一个字符串对象：

    String string1 = "abcd";
    String string2 = "abcd";

内存引用关系如下图所示：
> 📷 图注：字符串池

假如字符串允许修改，通过其中一个引用改动字符串内容，就会导致其他指向同一对象的引用读到被篡改的数据。

## 2. 缓存的哈希码

Java 程序里频繁需要计算字符串的哈希码（hashCode），最常见的就是作为 HashMap 的键或存入 HashSet。不可变性保证了字符串的内容与哈希码永远固定不变，算过一次就可以放心地缓存起来，后续每次取用都无需重新计算，查找效率高得多。

因此在 String 类源码中，专门留了一个字段用来缓存哈希码：

    private int hash;//this is used to cache hash code.

## 3. 其他对象中的字符串

来看下面这段示意代码：

    HashSet<String> set = new HashSet<String>();
    set.add(new String("a"));
    set.add(new String("b"));
    set.add(new String("c"));
     
    for(String a: set)
        a.value = "a";

在这个例子里，假设 String 是可变的，外部就能直接改掉集合元素的值，导致原本互不相同的元素全部变成同一个值，这直接破坏了 Set 不允许包含重复元素的设计契约。（当然，上面这段代码仅作示意，真实的 String 类并没有对外暴露可写的 value 字段。）

## 4. 安全

Java 标准库中大量核心类都用 String 传递关键参数，比如建立网络连接、打开本地文件等。如果 String 可变，字符串内容在通过校验后仍可能被外部持有的引用偷偷篡改，带来严重的安全隐患：方法以为自己连的是受信任的目标机器，实际连上的却是被掉包后的地址。在反射（Reflection）调用中同理，类名与方法名都以字符串形式传入，一旦可变也会引发安全漏洞。

看下面这个典型的场景：

    boolean connect(string s){
        if (!isSecure(s)) { 
    throw new SecurityException(); 
    }
        //here will cause problem, if s is changed before this by using other references.    
        causeProblem(s);
    }

## 5. 不可变保证了线程安全

不可变对象的状态自创建起就无法更改，可以在多个线程之间自由共享，天然省去了加锁同步的开销。

归根结底，Java 把 String 设计为不可变类，兼顾了内存复用与哈希缓存的效率、集合数据结构的一致性以及运行期安全性；这也是日常开发中推荐优先考虑不可变类的原因。

