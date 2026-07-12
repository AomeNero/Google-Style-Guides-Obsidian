---
title: AngularJS 风格指南
category: Style Guide
tags:
  - Google
  - Style Guide
  - AngularJS
  - JavaScript
  - Closure
---

# Google Closure 用户的 AngularJS 风格指南

## 背景

本文档是主要为 Google 工程师编写的文档外部版本。它描述了使用 Closure 的 AngularJS 应用推荐风格，如 Google 内部所使用的那样。更广泛的 AngularJS 社区成员可以根据自己的使用场景自由应用（或不应用）这些建议。

本文档描述了 google3 中 AngularJS 应用的风格。本指南补充并扩展了 [Google JavaScript 风格指南](https://google.github.io/styleguide/jsguide.html)。

**风格说明**：AngularJS 外部网页上的示例以及许多外部应用，使用的风格是自由使用闭包、偏好函数式继承、且不经常使用 [JavaScript 类型](https://github.com/google/closure-compiler/wiki/Types-in-the-Closure-Type-System)。Google 遵循更严格的 Javascript 风格以支持 JSCompiler 优化和大型代码库——参见 javascript-style 邮件列表。这不是 Angular 特有的问题，在本风格指南中不再进一步讨论。（如果你想进一步阅读：[Martin Fowler 关于闭包的文章](http://martinfowler.com/bliki/Lambda.html)、[更长的描述](http://jibbering.com/faq/notes/closures/)、[Closure 书籍](https://books.google.com/books/about/Closure_The_Definitive_Guide.html?id=p7uyWPcVGZsC)的附录 A 很好地描述了继承模式以及为什么偏好伪经典继承，[Javascript: The Good Parts](https://books.google.com/books/about/JavaScript.html?id=PXa2bby0oQ0C) 作为反论。）

## 1 Angular 语言规则

### 使用 Closure 的 goog.require 和 goog.provide 管理依赖

为你的项目选择一个命名空间，使用 goog.provide 和 goog.require。

```javascript
goog.provide('hello.about.AboutCtrl');
goog.provide('hello.versions.Versions');
```

**原因**：Google 的 BUILD 规则与 closure 的 provide/require 集成良好。

### 模块

你的主应用模块应该位于根客户端目录中。模块在定义之后不应被修改。

模块可以与其组件定义在同一个文件中（对于只包含一个服务的模块效果很好），也可以在单独的文件中将各个部分连接在一起。

**原因**：模块对于任何想要将其作为可重用组件包含的人来说应该是一致的。如果一个模块根据包含的文件不同而意味着不同的东西，那它就不是一致的。

### 模块依赖

模块应使用 Angular 模块的 "name" 属性来引用其他模块。

例如：

```javascript
// file submodulea.js:
goog.provide('my.submoduleA');

my.submoduleA = angular.module('my.submoduleA', []);
// ...

// file app.js
goog.require('my.submoduleA');

// 正确：使用 .name 属性
my.application.module = angular.module('hello', [my.submoduleA.name]);

// 错误：使用字符串字面量
my.application.module = angular.module('hello', ['my.submoduleA']);
```

**原因**：使用 my.submoduleA 的属性可以防止 Closure 预提交失败时抱怨文件被 require 但从未使用。使用 .name 属性可以避免字符串重复。

### 使用公共 externs 文件

这最大限度地允许 JS 编译器在存在来自 Angular 的外部提供的类型时强制类型安全，并且意味着你不必担心 Angular 变量以令人困惑的方式被混淆。

**Google 外部读者注意**：当前的 externs 文件位于 Google 内部目录中，但可以在 [GitHub](https://github.com/angular/angular.js/pull/4722) 上找到一个示例。

### JSCompiler 标志

**提醒**：根据 JS 风格指南，面向客户的代码必须经过编译。

**推荐**：使用 JSCompiler（默认与 js_binary 配合使用的 closure 编译器）和来自 `//javascript/angular/build_defs/build_defs` 的 `ANGULAR_COMPILER_FLAGS_FULL` 作为基础标志。

注意 - 如果你使用 `@export` 方法，需要添加编译器标志：

```
"--generate_exports",
```

如果你使用 `@export` 属性，需要添加以下标志：

```
"--generate_exports",
"--remove_unused_prototype_props_in_externs=false",
"--export_local_property_definitions",
```

### 控制器和作用域

控制器是类。方法应定义在 `MyCtrl.prototype` 上。

Google Angular 应用应使用 **'controller as'** 风格将控制器导出到作用域上。这在 Angular 1.2 中完全实现，可以在 Angular 1.2 之前的版本中模拟。

**Angular 1.2 之前：**

```javascript
/**
 * 首页控制器。
 *
 * @param {!angular.Scope} $scope
 * @constructor
 * @ngInject
 * @export
 */
hello.mainpage.HomeCtrl = function($scope) {
  /** @export */
  $scope.homeCtrl = this; // 这是 Angular 1.2 controller-as 之前的桥接方式

  /**
   * @type {string}
   * @export
   */
  this.myColor = 'blue';
};

/**
 * @param {number} a
 * @param {number} b
 * @export
 */
hello.mainpage.HomeCtrl.prototype.add = function(a, b) {
  return a + b;
};
```

模板：

```html
<div ng-controller="hello.mainpage.HomeCtrl"/>
  <span ng-class="homeCtrl.myColor">I'm in a color!</span>
  <span>{{homeCtrl.add(5, 6)}}</span>
</div>
```

**Angular 1.2 之后：**

```javascript
/**
 * 首页控制器。
 *
 * @constructor
 * @ngInject
 * @export
 */
hello.mainpage.HomeCtrl = function() {
  /**
   * @type {string}
   * @export
   */
  this.myColor = 'blue';
};

/**
 * @param {number} a
 * @param {number} b
 * @export
 */
hello.mainpage.HomeCtrl.prototype.add = function(a, b) {
  return a + b;
};
```

如果你使用属性重命名进行编译，请使用 `@export` 注解暴露属性和方法。记得同时 `@export` 构造函数。

模板：

```html
<div ng-controller="hello.mainpage.HomeCtrl as homeCtrl"/>
  <span ng-class="homeCtrl.myColor">I'm in a color!</span>
  <span>{{homeCtrl.add(5, 6)}}</span>
</div>
```

**原因**：将方法和属性直接放在控制器上，而不是构建作用域对象，更符合 Google Closure 的类风格。此外，使用 'controller as' 可以在多个控制器应用于一个元素时清楚地表明你正在访问哪个控制器。由于绑定中总是有一个 '.'，你不必担心原型继承会遮蔽原始值。

### 指令

所有 DOM 操作都应在指令内完成。指令应保持小型并使用组合。定义指令的文件应 goog.provide 一个返回指令定义对象的静态函数。

```javascript
goog.provide('hello.pane.paneDirective');

/**
 * 描述和用法
 * @return {angular.Directive} 指令定义对象。
 */
hello.pane.paneDirective = function() {
  // ...
};
```

**例外**：对于与视图其他部分断开连接的 DOM 元素，例如对话框或键盘快捷键，可以在服务中进行 DOM 操作。

### 服务

使用 `module.service` 在模块上注册的服务是类。除非你需要在创建类的新实例之外进行初始化，否则请使用 `module.service` 而不是 `module.provider` 或 `module.factory`。

```javascript
/**
 * @param {!angular.$http} $http Angular http 服务。
 * @constructor
 */
hello.request.Request = function($http) {
  /** @type {!angular.$http} */
  this.http_ = $http;
};

hello.request.Request.prototype.get = function() {/*...*/};
```

在模块中：

```javascript
module.service('request', hello.request.Request);
```

## 2 Angular 风格规则

### 保留 $ 给 Angular 属性和服务

不要使用 $ 来前置你自己的对象属性和服务标识符。考虑将这种命名风格保留给 AngularJS 和 jQuery。

**正确**：

```javascript
$scope.myModel = { value: 'foo' }
myModule.service('myService', function() { /*...*/ });
var MyCtrl = function($http) {this.http_ = $http;};
```

**错误**：

```javascript
$scope.$myModel = { value: 'foo' } // 错误
$scope.myModel = { $value: 'foo' } // 错误
myModule.service('$myService', function() { ... }); // 错误
var MyCtrl = function($http) {this.$http_ = $http;}; // 错误
```

**原因**：区分 Angular / jQuery 内置项和你自己添加的东西很有用。此外，$ 在 JS 风格指南中不是变量名的可接受字符。

### 自定义元素

对于自定义元素（例如 `<ng-include src="template"></ng-include>`），IE8 需要特殊支持（类似 html5shiv 的 hack）才能启用 CSS 样式。在针对旧版本 IE 的应用中请注意此限制。

## 3 Angular 技巧与最佳实践

这些不是严格的风格指南规则，而是作为在 Google 使用 Angular 的入门者的参考。

### 测试

Angular 为测试驱动开发而设计。

推荐的单元测试设置是 Jasmine + Karma（不过你可以使用 closure 测试或 js_test）。

Angular 提供了简单的适配器来在 Jasmine 测试中加载模块和使用注入器：
- [module](https://docs.angularjs.org/api/angular.mock.module)
- [inject](https://docs.angularjs.org/api/angular.mock.inject)

### 应用结构最佳实践

参考[目录结构文档](https://docs.google.com/document/d/1XXMvReO8-Awi1EZXAXS4PzDzdNvV6pGcuaF4Q9821Es/pub)，了解如何将控制器组织在嵌套子目录中，以及将所有组件（例如服务和指令）放在 'components' 目录中。

### 了解作用域继承的工作原理

参见 [Scope 原型继承的细微差别](https://github.com/angular/angular.js/wiki/Understanding-Scopes#wiki-JSproto)。

### 使用 @ngInject 进行依赖注入编译

这消除了添加 `myCtrl['$inject'] = ...` 来防止压缩破坏 Angular 依赖注入的需要。

用法：

```javascript
/**
 * 我的控制器。
 * @param {!angular.$http} $http
 * @param {!my.app.myService} myService
 * @constructor
 * @export
 * @ngInject
 */
my.app.MyCtrl = function($http, myService) {
  //...
};
```

## 4 最佳实践链接和文档

- GitHub 上 Angular 的 [Best Practices](https://github.com/angular/angular.js/wiki/Best-Practices)
- [Meetup 视频](https://www.youtube.com/watch?v=ZhfUv0spHCY)（非 Google 特定）

---

*最后更新：2013 年 2 月 7 日*
