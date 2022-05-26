# QUESTIONS ON STACKS
## QUESTION NUMBER: 01
### QUESTION: You are given a stack of N integers. You need to replace first element by last element and vice versa and continue the same for rest of the elements of stack. One thing you need to follow is, you should reverse the integer and then replace it. And also pop the integers after replacing.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE getNODE(int item)
{
    NODE n = (NODE)malloc(sizeof(struct stack));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    n->data = item;
    n->next = NULL;
    return n;
}

NODE push(NODE top, int item)
{
    NODE temp = getNODE(item);
    if(top==NULL)
        return temp;
    NODE cur = top;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return top;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void display_stack(NODE top)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int n, r, s;
        while(cur != NULL)
        {
            n = cur->data;
            s = 0;
            while(n!=0)
            {
                r = n%10;
                s = s*10 + r;
                n = n/10;
            }
            printf("%d ", s);
            cur = cur->next;
        }
        printf("\n");
    }
}


int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n, data, n_pop;
    NODE top = NULL;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &data);
        top = push(top,data);
    }
    scanf("%d", &n_pop);
    for(int i=0; i<n_pop; i++)
        top = pop(top);
    display_stack(top);
    return 0;
}
~~~

## QUESTION NUMBER: 02
### QUESTION: Bheem is having two boxes of cookies. He likes to share it with his best friends Chutki and Raju. He gives few cookies from first box to Chutki and few cookies from second box to Raju. As Bheem and Kalia are rivals, he doesn’t like to share cookies with Kalia. Therefore, Kalia decides to exchange the cookies from one box to another without worrying about the order of cookies. Bheem being not aware of this, can you help Kalia in exchanging the cookies?

Here cookies are integers.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE getNODE(int item)
{
    NODE n = (NODE)malloc(sizeof(struct stack));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    n->data = item;
    n->next = NULL;
    return n;
}

NODE push(NODE top, int item)
{
    NODE temp = getNODE(item);
    if(top==NULL)
        return temp;
    NODE cur = top;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return top;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE temp = top, prev = NULL;
        while(temp->next!=NULL)
        {
            prev = temp;
            temp = temp->next;
        }
        prev->next = NULL;
        free(temp);
    }
    return top;
}

void display_stack(NODE top)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        while(cur != NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE top1 = NULL;
    NODE top2 = NULL;
    int n1, n2, d;
    scanf("%d", &n1);
    scanf("%d", &n2);
    for(int i=0; i<n1; i++)
    {
        scanf("%d", &d);
        top1 = push(top1, d);
    }
    for(int i=0; i<n2; i++)
    {
        scanf("%d", &d);
        top2 = push(top2, d);
    }
    scanf("%d", &n1);
    scanf("%d", &n2);
    for(int i=0; i<n1; i++)
        top1 = pop(top1);
    for(int i=0; i<n2; i++)
        top2 = pop(top2);
    display_stack(top2);
    display_stack(top1);
    return 0;
}
~~~

## QUESTION NUMBER: 03
### QUESTION: Ptolem and Neil making experiments about the asteroids collision. Each asteroid will be having Size with a sign representing its direction (positive meaning right, negative meaning left). Both of them are provided with the stack of N aseroids. Ptolem and Neil pick asteroids Size from their stacks.

Conditions about collision:

a. If both asteroids Size are Positive or Negative then they will move in same direction (non-collision), then output is 0. Both the asteroids Size are removed from their stack.

b. If both asteroids Size have different signs then they will collide and output will be 1. Both the asteroids Size are removed from their stack.

c. If the asteriods Size is 0, it is neither positive nor negative. Hence only 0 will be removed from their stack. NOTE: Size – an integer indicating the Size of asteroid with Positive or Negative signs.

The experiment ends when either Ptolem or Neil or both stack is empty.
~~~
#include<stdio.h>
#include<stdlib.h>
#define max 100


typedef struct asteroids
{
    int top;
    int data[max];
}stack;


void push(stack *c);
void pop(stack*c);
int IsEmpty(stack *c);
void detect(stack *a , stack *b);


int main()
{
    stack a,b;
    int n,i;
    a.top=-1;
    b.top=-1;
    scanf("%d",&n);
      for(i=0;i<n;i++)
    {
        push(&a);
    }
        for(i=0;i<n;i++)
    {
        push(&b);
    }
        detect (&a,&b);


        return 0;
}



void push(stack *s)
{
    s->top++;

     scanf("%d",&s->data[s->top]);
}


void pop(stack *s)
{
    s->top--;
}


int IsEmpty(stack *s)
{
    if(s->top==-1)
{
    return 1;
}

    else{return 0;}
}



void detect(stack *a , stack *b)
{
int m=0,n=0;
while(IsEmpty(a)!=1  &&  IsEmpty(b)!=1)
{
if(a->data[a->top]==0)
{
pop(a);}

else if(b->data[b->top]==0)
{
pop(b);}
else if(a->data[a->top]>0  &&  b->data[b->top]>0)
{
pop(a);
pop(b);
n++;
printf("0 ");
}
else if(a->data[a->top]<0  &&  b->data[b->top]<0)
{
pop(a);
pop(b);
n++;
printf("0 ");
}
else
{
pop(a);
pop(b);
m++;
printf("1 ");
}
}
printf("\n%d",m);
printf("\n%d",n);
}
~~~

## QUESTION NUMBER: 04
### QUESTION: Lucky draw bot randomly picks the winners. It posts an announcement message listing all the winners in the channel immediately after the activity is closed. Everyone in the channel can see all the people joined the draw. Tryle team is conducting lucky draw contest, N number of users registered to the contest and all users will be provided with unique user id. Tryle team makes use of Stack to store all the N user id’s. It’s very difficult for the team to select the lucky winners among N users. So the team come-up with a solution to select the lucky winners.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE push(NODE top, int item)
{
    NODE tmp = (NODE)malloc(sizeof(struct stack));
    if(tmp==NULL)
    {
        printf("Memory error.\n");
        exit(0);
    }
    tmp->data = item;
    if(top==NULL)
        tmp->next = NULL;
    else
        tmp->next = top;
    return tmp;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void display(NODE top, int k)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int cw=0, cl=0;
        while(cur != NULL)
        {
            if(cur->data % k == 0)
            {
                printf("W ");
                cw++;
            }
            else
            {
                printf("L ");
                cl++;
            }
            cur = cur->next;
        }
        printf("\n%d\n%d", cw, cl);
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n, k, d;
    NODE top = NULL;
    scanf("%d %d", &n, &k);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        top = push(top, d);
    }
    display(top, k);
    return 0;
}
~~~

## QUESTION NUMBER: 05
### QUESTION: Stuart came up with a Stack problem! He first learns about stacks. Stack is a basic data structure where 3 operations can be done:
Push: You can push an element to the stack
Pop: You can pop the element from the stack
Top: You can access the value of the top element. He wants to modify the stack to perform the following operations as efficiently as possible!
There are 3 types of operations as describe below:
push x: Push element x onto the top of the stack.
pop: Pop the top element from the stack if not empty.
inc k v: Add v to each of the bottom k elements of the stack using above operations.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE push(NODE top, int item)
{
    NODE tmp = (NODE)malloc(sizeof(struct stack));
    if(tmp==NULL)
    {
        printf("Memory error.\n");
        exit(0);
    }
    tmp->data = item;
    if(top==NULL)
        tmp->next = NULL;
    else
        tmp->next = top;
    return tmp;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void inc(NODE top, int k,int v, int d)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int i =0;
        while(cur != NULL)
        {
            if(i>=(d-k))
                cur->data += v;
            printf("%d ", cur->data);
            i++;
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n_push, n_pop, k, v, d;
    NODE top = NULL;
    scanf("%d", &n_push);
    scanf("%d", &n_pop);
    scanf("%d", &k);
    scanf("%d", &v);
    for(int i=0; i<n_push; i++)
    {
        scanf("%d", &d);
        top = push(top, d);
    }
    for(int i=0; i<n_pop; i++)
        top = pop(top);
    d = n_push - n_pop;
    inc(top, k, v, d);
    return 0;
}
~~~

## QUESTION NUMBER: 06
### QUESTION: Arjun and Bheem are playing a game. In this game both of them are provided with the stack of n numbers. Strategy to play the game is: Arjun and Bheem pick an element from their stacks.
Method to be followed to play the game is:
a. If the number picked by Arjun is bigger than Bheem then this step's output is 1. Bheem removes the number that was picked from his stack.
b. If the number picked by Arjun is smaller than Bheem then this step's output is 2. Arjun removes the number that was picked from his stack.
c. If both have the same number then this step's output is 0. Both Arjun and Bheem remove the number that was picked from their stack. The game ends when at least one of them has no more elements to be picked.
The game ends when at least one of them has no more elements to be picked.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE push(NODE top, int item)
{
    NODE tmp = (NODE)malloc(sizeof(struct stack));
    if(tmp==NULL)
    {
        printf("Memory error.\n");
        exit(0);
    }
    tmp->data = item;
    if(top==NULL)
        tmp->next = NULL;
    else
        tmp->next = top;
    return tmp;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE top1 = NULL, top2 = NULL;
    int n,d;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        top1 = push(top1, d);
    }
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        top2 = push(top2, d);
    }
    return 0;
}
~~~
