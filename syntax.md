- 末尾加逗号会把表达式变成元组
  - ```
    x = [1, 2, 3],  # x 是一个 tuple，里面有一个 list
    ```
- [naming-conventions](https://peps.python.org/pep-0008/#naming-conventions)
- `os.environ` vs `os.getenv`
  - `os.environ['key']` raises an exception if the environmental variable `key` does not exist
  - `os.getenv('key')` does not raise an exception, but returns `None`
  - `os.getenv` is a wrapper to `os.environ.get`
- `is` vs `==`
  - `is`: 指针相同
  - `==`：值相同，常用于值和常量比较
- spread operator in python:
  - for dict: `**`
  - for tuple: `*`
- 列表推导式 List Comprehensions
  - 型如`numbers = [x for x in range(10)]`
## 类class
- Python import 并非只是把一个文本插入另一个文本而已。程序在第一次导入指定文件时，会执行如下steps: 
  1. 找到模块文件
    1. 如果模块module位于包package中，执行包初始化，即运行__init__.py。这使得__init__.py更适合作为common.py
  1. compile into bytecode 
  1. 执行模块的代码。在这之后，导入相同模块时，会跳过这些steps，而只提取内存中已加载的模块对象。已加载的模块存储在`sys.modules`表对象中。
- [getter and setter](https://realpython.com/python-getter-setter/)
## 类型Type
- 不强制在构建对象时指定泛型的类型
- 函数的参数类型和返回类型只是一种文档注解（类型注解）。
  - 用来增强代码可读性。
  - 类型注解并不会强制执行类型限制，因此对函数的性能没有影响
  - To check runtime type, use library `typeguard`
- Python 复数 4+3j 的类型为 ‘<class 'complex'>’
- [Python3 中，bool 是 int 的子类，True 和 False 可以和数字相加， True==1、False==0 会返回 True](https://github.com/davidkhala/python-utils/blob/ae7aa039383230ff10e5cfa45ce807de564e4412/tests/syntax_test.py#L114)

## 函数
> 大致而言，lambda就是没有预定义的函数
# Best practice
- Don't use enum, use string
- [Use `dict` than switch/case](https://cloud.tencent.com/developer/article/1540890)
- quote `'` or double-quote `"`
  - PEP 8 的建议非常简单：选一种风格，坚持用到底。

选一种风格，坚持用到底。
## context manager
- `with` 语句用于异常处理，封装了 `try…except…finally` 编码范式，提高了易用性。
  - `with` 语句实现原理建立在上下文管理器之上。
  - 上下文管理器是一个实现 `__enter__` 和 `__exit__` 方法的类。
  - `with` 语句的对象类必须是一个上下文管理器的实现
- `contextlib`里面提供了各种封装器，能将对象转化为context manager
## pylint
- Auto formatter: [autopep8](https://github.com/hhatto/autopep8)
- basic syntax check: `python -m compileall -q .`


### logging
请注意，根记录器的默认级别为 WARNING


