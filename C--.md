## Template
`template` is an abstraction concept which can polymorph according to the implementation. Such concept is similar with `generics` in Java.
```cpp
template <typename T>
T getMax ( const T &a, const T&b) {
    return (a>b?a:b);
}
``` 
`template` named `T` is declared without specific variable types. Then the template is used as a variable type for `getMax()` with two template parameters.
```cpp
    cout << "max value : " << getMax <int> (5,2) << endl; 
    // max value 5
    cout << "max value : " << getMax <float> (2.1,3.5) << endl; 
    // max value 3.5
    cout << "max value : " << getMax <char> ('x','p') << endl; 
    // max value x
}
```
The variable type is assigned during the program compilation. `getMax()` is called with different variable type. By assigning the type during the call with `<int>`, `<float> ` and `<char>`, the compiler will create a specialization of `getMax()` with designated variable type.    

***
## Stack
Is an container of objects that are inserted (push) and removed (pop) according to LIFO principle. Imagine having a tube, with an opening in one side, to contain a tennis balls. In this case, every tennis ball is the object and the tube is the stack. The first tennis ball that inserted into the stack will be at the bottom and the last tennis ball will be at the top. Since there is only one opening, only ball at the top will be accessible. By default, stack is a is a modified form of a *double ended queue* or *deque* to be short.  
```cpp
 template <class Type, class Container=deque<Type>> class stack;
```
Common functions associated with stack are:
```cpp
    stack.push(element) // insert element into the stack
    stack.pop() // remove latest element in the stack
    stack.empty() // return true if the stack is empty 
    stack.size() // return the stack size
    stack.top() // access the top element of the stack
```
 Stack declaration by including `<stack>`
```cpp
#include <iostream>
#include <stack>
int main() {
    // declare a stack of integer
    std::stack <int> newStack;
    // insert some element into the stack
    newStack.push (99);
    newStack.push (23);
    newStack.push (87);
    // get the stack size
    std::cout << "Stack size : " << newStack.size() << std::endl;
    while(!newStack.empty()) {
        // get latest element
        std::cout<<newStack.top()<<' ';
        // remove latest element
        newStack.pop();
    }
    std::cout << "\nStack size : " << newStack.size() << std::endl;
}
```
```cpp
output : 
Stack size : 3
87 23 99
Stack size : 0
```
```cpp
output : 
Stack size : 3
87 23 99
Stack size : 0
```