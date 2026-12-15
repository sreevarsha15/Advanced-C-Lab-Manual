EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

Aim:
To write a C program to display stack elements using an array.
Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
Program:
```
int stack[100],top,i;
void display()
{
    if(top==-1){
        printf("Stack is empty");
    }
    else{
        for(i=top; i>=0; i--){
            printf("%d\n",stack[i]);
        }
    }
}
```

Output:
<img width="849" height="620" alt="image" src="https://github.com/user-attachments/assets/4be6aaf6-9f9b-40f9-87bc-49bfa9892027" />

Result:
Thus, the program to display stack elements using an array is verified successfully.
 

EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
Program:
```
int stack[100];
int size=3, top=-1;
void push(int data){
    if(top==size-1){
        printf("Stack is full");
    }
    top++;
    stack[top]=data;
}
```
Output:

<img width="837" height="607" alt="image" src="https://github.com/user-attachments/assets/1ce99b4f-2048-4852-a17d-b5de6ec98e6c" />





Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
Aim:
To write a C program to display queue elements using array

Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
Program:
```
float queue[50];
int rear=-1, front=-1;
void display()
{
    int i=0;
    if(front==-1||front>rear)
    printf("No elements to display\n");
    else
    {
        for(i=front;i<=rear;i++)
        {
            printf("%.1f ", queue[i]);
        }
    }
}
```

Output:

<img width="809" height="532" alt="image" src="https://github.com/user-attachments/assets/959765a7-587f-4df6-81ba-5806ae530140" />



Result:
Thus, the program to display queue elements using array is verified successfully.


 
EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
Aim:
To write a C program to insert elements in queue using array.

Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

Program:
```
int size=10, rear=-1, front=-1;
char queue[50];
void enqueue(char data)
{
    if(rear<size)
    {
        if(front==-1)
        {
            front=0;
        }
        rear=rear+1;
        queue[rear]=data;
    }
}

```
Output:

<img width="824" height="464" alt="image" src="https://github.com/user-attachments/assets/465a9b14-d4ff-4d2b-b1f6-b59396e04335" />


Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY



Aim:

To create a function in C that deletes an element from a queue implemented using an array.

Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



Program:

```
int front, rear;
void dequeue()
{
    if(front==-1||front>rear)
    {
        printf("Queue Underflow.\n");
        return;
    }
    else
    {
        front=front+1;
    }
}
```

Output:

<img width="817" height="655" alt="image" src="https://github.com/user-attachments/assets/0d9fee4d-7665-46c4-92ed-f875e897581b" />



Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
