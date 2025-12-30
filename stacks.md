# Stack

A stack is a linear data structure that follows the principle of **Last In First Out(LIFO).** This means the last element that inserted inside the stack is removed first.

*linear data structures are a type of data structure where data elements are arranged sequentially or linearly.

![stack](assets/stack.png)

## Stack Operation

- Push: insert an element on top of a stack
- Pop: Remove an element from the top of a stack
- Peek: Get the value of the top element without removing it

## Implementation

```python
class Stack():
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        return self.items.pop()

    def peek(self):
        if not self.is_empty():
            return self.items[-1]

    def is_empty(self):
        return self.items == []

    def get_stack(self):
        return self.items

stack = Stack()
stack.push("1")
stack.push("2")
print(stack.get_stack())

stack.pop()
print(stack.get_stack())

print(stack.peek())
```
