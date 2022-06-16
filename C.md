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
## Custom Stack implementation
```cpp
    #define SIZE 10 // max stack

    class STACK {
        private:
            int num[SIZE];
            int top;
        public:
            STACK(); // default construcor
            int push(int);
            int pop();
            int isEmpty();
            int isFull();
            void display();
    };
    STACK::STACK(){
        top=-1;
    };
    int STACK::isEmpty(){
        return (top==-1?1:0);
    };
    int STACK::isFull(){
        return (top==(SIZE-1)?1:0);
    };
    int STACK::push(int n){
        if(isFull()) return 0;
        ++top;
        num[top]=n;
        return top;
    };
    int STACK::pop(){
        if (isEmpty()) return 0;
        int temp = num[top];
        --top;
        return temp;
    };
    void STACK::display(){
        cout<<"STACK : ";
        for (int i=top; i>=0; i--)
            cout<<num[i]<<' ';
        cout<<endl;
    };    
```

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

***
## Custom Double Ended Queue Implementation
```cpp
    #define SIZE 10
    class DEQ {
        private:
            int num[SIZE];
            int top;
            int bot;
            int cur;
        public:
            DEQ(); //default constructor
            int pushBot(int);
            int pushTop(int);
            int popBot();
            int popTop();
            int isBotEmpty();
            int isTopEmpty();
            int isEmpty();
            int isFull();
            void display();
    };
    DEQ::DEQ(){
        top = SIZE;
        bot = -1;
    };
    int DEQ::isTopEmpty(){
        return (top==SIZE?1:0);
    }
    int DEQ::isBotEmpty(){
        return (bot==-1?1:0);
    }
    int DEQ::isEmpty(){
        return (isBotEmpty() && isTopEmpty());
    };
    int DEQ::isFull(){
        return ((bot+1==top)?1:0);
    };
    int DEQ::pushBot(int n){
        if(isFull()) return 0;
        ++bot;
        num[bot]=n;
        return bot;
    };
    int DEQ::popBot(){
        if (isBotEmpty()) return 0;
        int temp = num[bot];
        --bot;
        return temp;
    };
    int DEQ::pushTop(int n){
        if(isFull()) return 0;
        --top;
        num[top]=n;
        return top;
    };
    int DEQ::popTop(){
        if (isTopEmpty()) return 0;
        int temp = num[top];
        ++top;
        return temp;
    };
    void DEQ::display(){
        cout << bot << " " << top<<endl;
        cout<<"BOT-->";
        for (int i=bot; i>=0; i--)
            cout<<num[i]<<' ';
        for (int i=SIZE-1; i>=top; i--)
            cout<<num[i]<<' ';
        cout<<"-->TOP";
        cout<<endl;
    };
```
This double ended queue can be describes as an empty tube with a thin plastic in it. The tube has opening in both side then placed horizontally. You can put an item, i.e ball, trough either hole. 

This double ended queue can be improved further by making it circular. The current situation only allows a ball to be taken out from one side of hole if the ball comes in through  that hole. For example, if the tube can contains 10 balls then 4 balls are inserted through hole A and 6 balls are `push-ed` through hole B, you can only `pop-from-HoleA` 4 times, and the 5th times will produce nothing since all the balls that comes through hole A has been pop-ed.
