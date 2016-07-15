Entry类型：这是一个HashMap类的内部静态类。实现了Map.Entry接口。接受两个模板参数K和V.key和hash一旦在构造函数中被初始化，就不可改变，并且由于有next的存在，Entry可以构成一个单向链表。
HashMap的数据结构:HashMap用了一个名字为table的Entry类型数组；数组中的每一项又是一个Entry链表。 
![](http://dl.iteye.com/upload/attachment/523988/5242acdf-5c7d-3ea2-8adc-19da1360da94.jpeg)
http://zengzhaoshuai.iteye.com/blog/1131890