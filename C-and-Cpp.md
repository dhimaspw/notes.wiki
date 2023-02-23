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

***
## Linked List
Is a dynamic data structure to store item without specifying exact number of container. Therefore, Linked List can be continuously resized.
### Linked List vs Array
- Total Size
    Array have fixed size, while Linked List size is dynamic
- Resize
    To resize an array, we have to allocate new memory, copy modified array to the new memory, then release the old memory. However, to resize a Linked List is quite easy since each item have the pointer to the next item.
- Access
    Array item can be accessed through the index. However, Linked List requires to traverse from the head until specified item.
- Location
    Elements are at contiguous location since the memory is allocated according to the array size. However, location of Linked List elements are not contiguous.
- Space
    Array not require extra memory space for pointer of the next item. However, Linked List will require extra memory space to save pointer to the next element.


```cpp
// initialization
struct Node
{
   struct Node *next;
   int data;
};

// Declaration
struct Node *head = NULL;

```
Linked List is declared along with the data it may contain and the pointer to the next element. In the example above, there is only 1 type of `integer` data and a pointer to the next element.
```cpp
void insertFirst(Node **head, int data){
    //replace head
    struct Node *temp = new Node;
    temp->data = data;
    temp->next = (*head);
    (*head) = temp;
    count ++;
}
void insertLast(Node **head, int data){
    struct Node *temp = new Node;
    struct Node *node = (*head);
    while (node->next!=NULL) {
        node = node->next;
    }
    temp->data = data;
    node->next = temp;
    count ++;
}
```
Basic operation of Linked List is to it as the first element (head). It is done by creating a temporary node that held the desired value then set its next pointer into current head. After that set the temporary node as the new head. 
To insert new element at the end, we have to traverse from head to the last element (which signified by NULL pointer). Then create a new node with desired value and set the current last node next pointer into it. 
The `count` variable is just a global variable that may comes in handy to get information about total of elements in the Linked List.  
```cpp
void insertAfterIndex(Node **head, int index, int data){
    // prevent out of bounds insertion
    if (index > count) return;
    if (index+1 == count) {
        insertLast(head,data);
        return;
    }
    int current = 0;
    struct Node *temp1 = (*head);
    while (current!=index) {
        current ++;
        temp1 = temp1->next;
    }
    struct Node *temp2 = new Node;
    temp2->data = data;
    temp2->next = temp1->next;
    temp1->next = temp2;
    count++;
}
void insertAfterData(Node **head, int target, int data){
    int current = 0;
    struct Node *temp = (*head);
    while (current < count) {
        if (temp->data == target) {
            insertAfterIndex(head,current,data);
        } 
        temp = temp->next;
        current ++;
    }
}
```

.... .... ....
work in progress
.... .... ....

```cpp
// Online C++ compiler to run C++ program online
#include <iostream>

using namespace std;

struct Node
{
   int data;
   struct Node *next;
};
int count = 0;
void print (Node *node) {
    while (node!=NULL) {
        cout << node->data << " ";
        node = node->next;
    }
    cout << endl;
};

void insertFirst(Node **head, int data){
    //replace head
    struct Node *temp = new Node;
    temp->data = data;
    temp->next = (*head);
    (*head) = temp;
    count ++;
}
void insertLast(Node **head, int data){
    struct Node *temp = new Node;
    struct Node *node = (*head);
    while (node->next!=NULL) {
        node = node->next;
    }
    temp->data = data;
    node->next = temp;
    count ++;
}

void insertAfterIndex(Node **head, int index, int data){
    // prevent out of bounds insertion
    if (index > count) return;
    if (index+1 == count) {
        insertLast(head,data);
        return;
    }
    int current = 0;
    struct Node *temp1 = (*head);
    while (current!=index) {
        current ++;
        temp1 = temp1->next;
    }
    struct Node *temp2 = new Node;
    temp2->data = data;
    temp2->next = temp1->next;
    temp1->next = temp2;
    count++;
}
void insertAfterData(Node **head, int target, int data){
    int current = 0;
    struct Node *temp = (*head);
    while (current < count) {
        if (temp->data == target) {
            insertAfterIndex(head,current,data);
        } 
        temp = temp->next;
        current ++;
    }
}

void removeFirst(Node **head){
    struct Node *temp = (*head);
    (*head) = temp->next; 
    count --;
}
void removeLast(Node **head){
    // traverse
    struct Node *temp1 = (*head);
    struct Node *temp2 = new Node;
    while (temp1->next != NULL) {
        temp2 = temp1;
        temp1 = temp1->next;
    }
    temp2->next = NULL;
    count --;
}

void removeAtIndex(Node **head, int index){
    // prevent out of bonds deletion
    if (index > count) {return;}

    if (index == 0) {
        // delete first
        removeFirst(head);
        return;
    } else
    if (index+1 == count) {
        // delete last
        removeLast(head);
        return;
    }
    
    int current = 0;
    struct Node *temp1 = (*head);
    struct Node *temp2 = new Node;
    while (current!=index) {
          current ++;
          temp2 = temp1;
          temp1 = temp1->next;
    }
    temp2->next = temp1->next;
    count --;
    return;
}
void removeAllData(Node **head, int target){
    int current = 0;
    int found = 0;
    
    struct Node *temp1 = (*head);
    while (current<count) {
        if (temp1->data == target) {
            removeAtIndex(head,current);
            current --;
        }
        current ++;
        temp1 = temp1->next;
    }
}

int main() {
    struct Node *head = NULL;

    print (head);
    insertFirst(&head,10);
    insertFirst(&head,2);
    insertFirst(&head,1);
    insertLast(&head,2);
    insertLast(&head,1);
    insertLast(&head,2);
    insertFirst(&head,1);
    print (head);
    insertAfterIndex(&head,8,100);
    print (head);
    insertAfterIndex(&head,8,101);
    insertAfterIndex(&head,0,102);
    print (head);
    insertAfterData(&head,1,-1);
    print (head);
    return 0;
}
```
***