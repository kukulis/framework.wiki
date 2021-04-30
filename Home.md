# Framework principles

## Introduction

What is a framework after all? 

In general, framework is a set of rules which should be kept in the application developing process plus base code libraries and coding instrumental scripts.

What is a rule in general? This is nothing else but limitations to be kept during developing process.

There is proverb saying that: **perfect is an enemy of good** . What does it mean? This means that we should not expect to create such a framework, which solves all our future problems. So the following idea unfolds: If we can't make a perfect framework, then we should make just good enough framework. Also every framework will have its **shortcommings**. The question is, if these **shortcommings** will block the developing process or not. So if a framework if doesn't help then at least it should not obstruct a programmers work. So the **flexible** term evolves, which means that you should be able to do the same in several ways, because when one way is blocked, you go another :).

Lets describe "good" framework traits/statements.

1. Easy to learn;
1. Easy to read code;
1. Easy to add business logic features, (good developing performance);
1. Easy to modify code, easy to scale;
1. Easy to reuse code;
1. Final application easy to maintain;
1. Final application is stable reliable;
1. Final application is efficient in speed, memory consumption, disk consumption;
1. Final application satisfies client needs.



## Good in more technical terms

Lets break down the traits/statements and see how they are achieved using IT good practices.

Lets analyze these rules first:

* Easy to learn;
* Easy to read code;
* Easy to add business logic features, (good developing performance);

The code must be explicit about what it is doing. Of course framework doesn't force a bad programmer to make a good code but still, if it is easy to navigate code and easy understand what it is doing even if we do not know full ideas of the framework, then the framework is good.

So with these statements we may evaluate the framework if it is good or not in **euristic way** or in **practice**, but on theoretical basis we propose **functional programming** principle.
There are special languages which work on **funcional programming** principles, which are not very popular, but here we will try to adopt the best what **functional programming** proposes. For example **java** programming language proposes **lambda expressions**, **php** proposes array_map, array_filter functions, which work in **lambda expression** principle.

The features giving most benefit to functional programming are those:

* immutable argument data;
* data processing encapsulation;
* data processing determinism;

**Immutable argument data** means, that when you pass arguments to a function, they should not be changed after function ends its work. 
For example when you want to modify an array/object in a function, you must create a new array/object and copy each element from the source array and fill modified data.
This **increases readability** greatly, because you must not search in the code where your data is changed, as data you need appears once in your code. This feature increases ability to use simultaneous processing too, as the main problem for simultaneous processing is when two different threads are trying to modify the same data. **immutable arguments** principle completely solves this problem.

**data processing encapsulation** means that all data you need fro calculation, you must pass through function arguments. **No** global variables, **no** class parameters, **no** outside data should be received or modified during function execution.
This also greatly increases readability as you feel safe when you call a function, because you know that it will not make any unexpected actions. When you really need to get data from outside (webservice or database) or write to outside (webservice or database), then you should write a separate function **specialized** for that task. And a business logic should be separated to different function which fully contracts **data processing encapsulation** principle.

**data processing determinism** means, that when you put same arguments to the function twice (or as many times you want), you should **always** receive the same result. 
Actually this principle evolves from the **data processing encapsulation** or as we may say both of them comes in one couple.
The main advantage of this principle is that you may now cover your code with **tests**, because when result is determined, your test result directly depends only on if the **tested function** is modified or not, but will not depend if "something" is changed in your program/system.

Lets take next group of traits.

* Easy to modify code; 
* Easy to scale;
* Easy to reuse code;

For these requirements we propose two objective programming principles:

* high cohesion;
* low coupling.

Cohesion is a class/function specialization. **High cohesion** means, that classes functions must be as much specialized as possible. This lets them to reuse elsewhere. Because if elsewhere you need to do one thing, and the class/function is doing two things, where second thing is not what you want, then you will not be able to reuse it. This correlates well with "functional programming" principle where you separate calculation code and a data read/write to outside resources code, to a separate functions or classes, to meet **data processing determinism** requirement, but in the same way you increase specialization/cohesion of your function/class.
When you have a high cohesion functions, you also modify your code easier because when you want to modify one thing, you rewrite one function/class, but if the function/class does two things, then after rewriting the code which does first thing you must also copy code which makes this second thing; and this is usually bad sign.

Coupling is a term which describes how strong classes/function (more classes in this case) are related to each other. **Low coupling** means that classes have weak relation or none at all. This helps you to modify a code without being afraid that it will affect system functionality where you were not planned to modify.
This is a usual problem of all big systems, because when systems grow larger, it comes harder and harder to make small changes, because each changes affects the whole system's work. This is an example of **high coupling** (BAD), instead of **low coupling** (GOOD) in your system.

Later we will give examples where the **low coupling** and **high cohesion** are used in good and in a bad manner, and we will propose how to solve them.

Lets take the next group of "good traits":

* Final application easy to maintain;
* Final application is stable reliable;
* Final application is efficient in speed, memory consumption, disk consumption;
* Final application satisfies client needs.




