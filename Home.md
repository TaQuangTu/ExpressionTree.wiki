# Expression Tree Implementation C++ language
### This is description for using **ExpressionTree** in C++ language code by Ta Quang Tu.

First of all, I want to emphasize that the source is not good choice for you to use it in big projects, because the source is not fully function and maybe some bugs exist in it. However, you can use it for school task, small project that use simple expressions to save your time instead of creating another expression tree.
Below is usage of ExpressionTree.

**Step 1**: Download [source](https://github.com/TaQuangTu/ExpressionTree/blob/master/ExpressionTree.h) code and add to your project.

You don't need to know what I wrote in the source, because my coding convention is not good and it too long to read. So, just enjoy.

**Step 2**: Use the expression as follow example:

In _main.cpp_ file

#include"ExpressionTree.h"

using namespace std;

`int main()`

`{`

    `map<string,string> m;`

    `m["a"] = 12.5;`

    `m["bb"] = 15;`

    `m["CC"] = 144;`

   `ExpressionTree ex;`

   `ex.setExpression("a+b*c");`

    `ex.getValue(m); //this function will return to 12.5 + 15*144`

   `return 0;`

`}`
