# 概述

## 特性

* 支持手动注册bean实例
* 支持注册bean类型原型，由DI容器自动实例化并托管bean实例
* 支持根据名称、类型获取DI容器托管的bean实例
* 支持根据类型手动生成新的bean实例并返回
* 支持配置项注入并转换成对应的基本类型
* 支持匿名字段的bean注入

## 入门指南 <a href="#quickstart" id="quickstart"></a>

* [概述](README.md)
* [快速入门](quickstart/quickstart.md)

## bean

* [注册实例](bean/registerbean.md)
* [注册结构体](bean/providebean.md)
* [获取bean](bean/getbean.md)
* [手动实例化](bean/instance.md)
* [生命周期](bean/lifecycle.md)

## 标签 <a href="#tag" id="tag"></a>

* [aware](tag/aware.md)
* [value](tag/value.md)

## 配置项管理器 <a href="#valuestore" id="valuestore"></a>

* [接口定义](valuestore/definition.md)
* [内置管理器van](valuestore/van.md)

## 其他 <a href="#others" id="others"></a>

* [UnsafeMode不安全模式](others/unsafemode.md)
* [beanName生成策略](others/beanname-generate-rule.md)
* [注入匿名字段](others/wire-anonymous-field.md)
* [日志打印](others/log.md)
