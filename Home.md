## What is the Type System

[`Type System` in Wiki](https://en.wikipedia.org/wiki/Type_system)

类型系统使用了证明论（Proof theory）方法，通过给程序中的值指定不同的种类，来证明程序的某些行为不会发生。

### > 
安全性如果一块代码不会产生『未捕获的错误』，就称它为安全的（safe）。如果语言中的所有程序都是安全的，就称该语言是安全的。因此，语言如果具有安全性，就不会发生潜在的运行时错误。无类型语言和类型化的语言都可以保障安全性。无类型语言可以使用运行时检测来实现，而类型化的语言通过类型来拒绝那些可能会出现不安全性质的程序，类型化的语言也可能会混用运行时检测和类型校验。

### 类型化
类型化程序中的变量在程序执行期间，可能会有不同的取值范围，我们把变量可取值的最大范围称为这个变量的类型（type）。例如，具有类型Boolean的变量x，在程序执行期间，只能取布尔值。指定类型之后的程序设计语言，称为类型化的语言（typed language）。如果一个语言，不限制变量的取值，就称为无类型语言（untyped language），我们既可以说它不具有类型，也可以说它具有一个通用类型，这个类型的取值范围是程序中所有可能的值。


### 类型标记
类型标记类型系统是类型化语言的一个组成部分，它用来计算和跟踪程序中所有表达式的类型，从而判断某段程序是否表现良好（well behaved）。类型化语言是得益于类型系统，而与代码中是否具有类型标记无关。如果程序语言的语法中含有类型标记，就称该语言是显式类型化的（explicitly typed），否则就称为隐式类型化的（implicitly typed）。主流类型化的语言，都是显式类型化的。但是，ML和Haskell可以省略类型声明，它们的类型系统会自动推断出程序的类型。

### 什么是『错误』判断一块代码是否具有运行时错误，这个问题是不可判定的，即，在不运行这块代码的情况下，不存在一个通用算法回答是或否。因此，实际操作上，我们需要缩小待排除的运行时错误的范围。我们指定一个运行时错误的子集，它包含所有的『未捕获的错误』，还包含一部分『被捕获的错误』，我们称这些错误为『被禁止的错误』（forbidden error）。

### Type Systems: Static vs. Dynamic


### What is The Type Safety

### Specifying Types: Manifest vs. Implicit

### Checking Types: Nominal vs. Structural

### Type Safety: Strong [ick!], Weak [ick!], Sound

## The Type System Of The Language `Golang` 




## Reference
* Articles
1. [A Primer on Type Systems](https://www.cs.uaf.edu/users/chappell/public_html/class/2018_spr/cs331/docs/types_primer.html)
2. [柯里化的前生今世（十）：类型和类型系统 作者：何幻](https://zhuanlan.zhihu.com/p/34200056)

* Videos