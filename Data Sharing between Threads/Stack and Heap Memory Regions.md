## Stack -

![[Pasted image 20260615234215.png]]

Each stack region belongs to particular thread

### What is Stack

Memory region Where - 

 - methods are Executed.
 - Whenever we pass an argument to a function it is passed on stack.
 - Local variables are stored

<u>Stack + Instruction Pointer = State of each threads execution.</u>

![[Pasted image 20260615222724.png]]
![[Pasted image 20260615222742.png]]

### Stack Properties

- All variables belong to the thread executing on that stack.
- Statically allocated when the thread is created.
- the stacks size is fixed, and relatively small (platform specific)
- if our calling hierarchy is too deep. We may get an StackOverflow Exception. (Risky with recursive calls)

## Heap -

The heap is shared memory region that belongs to the process.

![[Pasted image 20260615223512.png]]

All the threads share whatever data is located on the heap and can access and allocate object at heap any moment.

### What is allocated on the Heap ?

- Objects (anything created using new operator).
- Members of classes
- static variables

### Heap Memory Management

- Governed and managed by Garbage Collector.
- Objects - stays as long as we have a reference to them.
- Members of classes - exist as long as their parent object exist (same life cycle as their parents).
- Static variables - stays forever.

### Objects vs References

References and the objects are not the same.

![[Pasted image 20260615224235.png]]

References can be allocated on the stack and also can be allocated on the heap if they are members of class.

On the Other hand Objects always allocated on the heap.
