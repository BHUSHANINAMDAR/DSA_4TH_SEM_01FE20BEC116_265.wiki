# QUESTIONS ON QUEUES
## QUESTION NUMBER: 01
### QUESTION: The National Bank of India announces special schemes for agricultural loans. The schemes include short term loan with a maximum amount of 50000 and long-term loan not exceeding 1,00,000. Farmers from the neighbouring villages visited the bank to avail the loan. Each day the bank can process at most 10 loan applications for both the schemes together. The farmers have to stand in the queue depending on the nature of their loan applied. The applications are processed from each queue starting with short term queue. Find the total loan amount applied for short term and long-term loans separately. Find the total number of applications processed on a day.

Farmer details: Name, Type of loan, Amount.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct queue
{
    char type[10];
    char name[20];
    int amt;
    struct queue *next;
} *NODE;

NODE front = NULL;
NODE rear = NULL;

NODE getNode()
{
    NODE newNode;
    newNode=(NODE)malloc(sizeof(struct queue));
    if(newNode==NULL)
    {
        printf("Memory not alloted\n");
        return NULL;
    }
    scanf("%s %s %d", newNode->name, newNode->type, &newNode->amt);
    newNode->next=NULL;
    return newNode;
}

void enqueue()
{
    NODE newnode = getNode();
    if(rear==NULL)
    {
        front=rear=newnode;
    }
    else
    {
        rear->next=newnode;
        rear=newnode;
    }
}

void displayAll()
{
    NODE cur = front;
    int flag = 0, count = 0;
    int s_amt = 0, l_amt = 0;
    if(front==NULL)
    {
        printf("Queue Empty\n");
        return;
    }
    printf("Short term Application details\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"short")) && cur->amt<=50000)
        {
            printf("%s %s %d\n", cur->name, cur->type, cur->amt);
            flag = 1;
            count++;
            s_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    else
        printf("%d\n", s_amt);
    flag = 0;
    cur = front;
    printf("Long term Application details\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"long")) && cur->amt<=100000)
        {
            printf("%s %s %d\n", cur->name, cur->type, cur->amt);
            flag = 1;
            count++;
            l_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    else
        printf("%d\n", l_amt);
    printf("%d\n", count);
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
        enqueue();
    displayAll();
    return 0;
}
~~~

## QUESTION NUMBER: 02
### QUESTION: On the release date of the movie Venom 2, there is a huge line at the ticket counter at INOX and price of each ticket is 300Rs. To manage the huge number of ticket buyers, the INOX staff named Vikram requests the people to form new line formed in such a way that maximum K number of people who have age between 18 to 25, are allowed. Display the content of new line. One of the person standing in new line wants to know his/her position and requests INOX staff to tell his/her position. After approving the request of the person, INOX staff displays the current position. Help INOX staff to display total amount collected in both lines. The people in line are recognized by Name and Age.
Farmer details: Name, Type of loan, Amount.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct queue
{
    char name[20];
    int age;
    struct queue *next;
} *NODE, *NODE1;

NODE front = NULL;
NODE rear = NULL;

NODE1 f = NULL;
NODE1 r = NULL;

NODE getNode()
{
    NODE newNode;
    newNode=(NODE)malloc(sizeof(struct queue));
    if(newNode==NULL)
    {
        printf("Memory error\n");
        return NULL;
    }
    scanf("%s %d", newNode->name, &newNode->age);
    newNode->next=NULL;
    return newNode;
}

NODE1 getNode1(NODE curr)
{
    NODE1 n = (NODE1)malloc(sizeof(struct queue));
    if(n==NULL)
        return NULL;
    strcpy(n->name,curr->name);
    n->age = curr->age;
    n->next = NULL;
    return n;
}

void enqueue()
{
    NODE newnode = getNode();
    if(rear==NULL)
    {
        front=rear=newnode;
    }
    else
    {
        rear->next=newnode;
        rear=newnode;
    }
}

void enqueue1(NODE1 newnode)
{
    if(r==NULL)
    {
        f=r=newnode;
    }
    else
    {
        r->next=newnode;
        r=newnode;
    }
}

void display(int N, int a, char match[20])
{
    if(front==NULL)
    {
        printf("Queue empty\n");
        return;
    }
    int n = 0, sum1, sum2;
    NODE cur = front;
    NODE1 temp = NULL;
    while(cur!=NULL)
    {
        if(cur->age>=18 && cur->age<=25 && n<=a)
        {
            temp = getNode1(cur);
            enqueue1(temp);
            n++;
        }
        cur = cur->next;
    }
    sum1 = n*300;
    sum2 = (N-n)*300;
    temp = f;
    int i = 1;
    n=0;
    while(temp!=NULL)
    {
        printf("%s %d\n", temp->name, temp->age);
        if(!(strcmp(temp->name,match)))
            n = i;
        i++;
        temp = temp->next;
    }
    printf("%d\n", n);
    printf("%d\n", sum2);
    printf("%d\n", sum1);
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n, a;
    char match[20];
    scanf("%d %d", &n, &a);
    if(n==0)
    {
        printf("N should be greater than 0");
        return 0;
    }
    for(int i=0; i<n; i++)
        enqueue();
    scanf("%s", match);
    display(n,a,match);
    return 0;
}
~~~

## QUESTION NUMBER: 03
### QUESTION: A new game is introduced in the World Wrestling Event, wherein the competition is conducted across Countries. King is 1st player representing country Oman and Sultan 2nd player representing country India. In the game, there is a circle with N points, 1 dumble of weight W is placed at each point. The mind game here is that now the player has to pick a chit which represents K. If the weight is a modulus of K and is greater than the next dumble, only then he has to lift the dumble and that particular weight is added to the dumble score. Then the crew boy removes the lifted dumble from the circle. Once the player reaches last dumble, weight of last dumble is compared with first dumble. Also if there is only one dumble, the players stop the process of lifting. Apply Problem Solving and find out whose dumble score is highest.
~~~
#include<stdio.h>
#include<stdlib.h>
#define MAX 20
typedef struct Q
{
int rear;
int front;
int elements[MAX];
}Queue;
int full(Queue *m)
{
if((m->rear+1)%MAX==m->front)
return(1);
return(0);
}
void enqueue(Queue *m)
{
int x;
scanf("%d",&x);
if(m->rear==-1)
m->rear=m->front=0;
else
m->rear=(m->rear+1)%MAX;

m->elements[m->rear]=x;
}
void count(Queue *m,int k1,int k2)
{
int i,count1=0,count2=0;

for(i=m->front;i!=m->rear;i=(i+1)%MAX)
{
  if(m->elements[i]%k1==0 && m->elements[i]>m->elements[i+1])
  count1=count1+m->elements[i];
  if(m->elements[i]%k2==0 && m->elements[i]>m->elements[i+1])
  count2=count2+m->elements[i];
}
  if((m->elements[i]%k1==0) && (m->elements[i]>m->elements[m->front]))
  count1=count1+m->elements[i];
  if(m->elements[i]%k2==0 && m->elements[i]>m->elements[m->front])
  count2=count2+m->elements[i];
printf("%d\n%d",count1,count2);
if(count1>count2)
printf("\nThe winner is King");
if(count1<count2)
printf("\nThe winner is Sultan");
}

int main()
{
Queue q;
q.front=-1;
q.rear=-1;
int N,M,k1,k2,i;
scanf("%d%d",&N,&M);
if(M<=1)
{
printf("Minimum number of players should be 2");
exit(0);
}
scanf("%d%d",&k1,&k2);
for(i=0;i<N;i++)
{
if(full(&q))
printf("queue is full");
else 
enqueue(&q);
}
count(&q,k1,k2);
    return 0;
}
~~~

## QUESTION NUMBER: 04
### QUESTION: Round Robin is a popular CPU scheduling algorithm in operating systems where each process is assigned a fixed time slot for execution in a cyclic way. CPU is assigned to the process on the basis of FCFS for a fixed amount of time. This fixed amount of time is called as time quantum or time slice. After the time quantum expires, the process is removed and sent to the ready queue. Then, the CPU is assigned to the next arrived process. Apply problem solving framework to simulate round robin algorithm and display the queue of processes and ready queue after M number of cycles.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct process {
    int name;
    int time;
    struct process * next;
} * e;

e f=NULL;
e r=NULL;

void read()
{
    int n;
    scanf("%d",&n);
    for(int i=0;i<n;i++){
    e temp = (e)malloc(sizeof(struct process));
    
        scanf("%d%d",&temp->name,&temp->time);
        if(f==NULL){
            f=r=temp;
        }
        else{
            r->next = temp;
            r=temp;
        }
    }
    
}

void display(){
    int t,m;
    char T[5],M[5];
    scanf("%s%d%s%d",T,&t,M,&m);
    t=t*m;
    e cur=f;
    while(cur!=r->next){
        cur->time-=t;
        cur=cur->next;
    }

    int flag=0;
    cur=f;
    while(cur!=r->next)
    {
        if(cur->time>0){
            printf("%d %d\n",cur->name,cur->time);
            flag=1;
        }
        cur=cur->next;

    }
    if(flag==0)
        printf("Queue Empty\n");
    cur=f;
    flag=0;
    printf("Ready Queue\n");
    int a[50];
    int l=0;
    int cnt=0;
    while(cur!=r->next)
    {
        if(cur->time<=0){
            a[l]=cur->name;
            cnt++;
            l++;
            flag=1;
        }
        cur=cur->next;

    }
    if(flag==0)
        printf("Queue Empty");
    
    for(l=cnt-1;l>=0;l--){
        printf("%d 0\n",a[l]);
    }
}

int main(){
    read();
    display();
    return 0;
}
~~~

## QUESTION NUMBER: 05
### QUESTION: One of the utility bill payments company wants to build a mobile recharge application for end users. The application should support all the network providers available in the market. The flow is, the user sends SMS in predefined format and application should parse the message and do the recharge accordingly.

Now, the biggest challenge is the application gets a huge number of recharge requests during the peak hours and is not able to process each request, so the company is looking for some strategy where all the requests are parked when they come and processed one by one. Initially all the requests are parked together and then the prepaid and post-paid requests are separated. The company would like to know the total amount of money collected towards prepaid and post-paid mobile recharge. Apply Problem Solving Framework to simulate the above scenario.
~~~
#include <stdio.h>
#include <stdlib.h>
#include<string.h>
struct recharge
{
    char type[10];
    long long int mobileno;
    int amt;
    struct recharge *next;
};
typedef struct recharge *node;

node getnode()
{
    node newn;
    newn = (node)malloc(sizeof(struct recharge));
    if (newn == NULL)
    {
        printf("Not created\n");
        exit(0);
    }
    newn->next = NULL;
    scanf("%lld %d %s",&newn->mobileno,&newn->amt,newn->type);
    return newn;
}

node insert_rear(node head)
{
    node newn=NULL,cur=NULL;
    newn=getnode();
    if(head==NULL)
    {
       return newn;
    }
   else
    {
        cur=head;
        while(cur->next!=NULL)
        {


        cur=cur->next;
        }
        cur->next=newn;
    }
    return head;
}

void recharg(node head)
{
    int a=0,b=0,flag1=0,flag2=0;
    node cur=NULL;
        cur=head;
        printf("Postpaid Requests\n");
        while(cur!=NULL)
        {
            if(strcmp(cur->type,"postpaid")==0)
            {
                a=a+cur->amt;
                flag1=1;
            }
            cur=cur->next;
        }
            if(flag1==1)
            {     
                cur=head;
                 while(cur!=NULL)
                 {
                     if(strcmp(cur->type,"postpaid")==0)
                     {
                        printf("%lld %d %s\n",cur->mobileno,cur->amt,cur->type);
                     }cur=cur->next;
                  }
                printf("%d\n",a);
            }
            else
            {
                printf("Queue Empty\n0\n");
            }

         cur=head;
        printf("Prepaid Requests\n");
    
        while(cur!=NULL)
        {
            if(strcmp(cur->type,"prepaid")==0)
            {
                
                b=b+cur->amt;
                flag2=1;
            }
            cur=cur->next;
        }
        if(flag2==1)
        {     
           cur=head;
           while(cur!=NULL)
           {
               if(strcmp("prepaid",cur->type)==0)
               {
                   printf("%lld %d %s\n",cur->mobileno,cur->amt,cur->type);
               }            cur=cur->next;
          } 
           printf("%d\n",b);
        }
       else
      {
          printf("Queue Empty\n0\n");
      }
}

int main()
{
    node head=NULL;
    int i,N;
    scanf("%d",&N);
    if(N>0)
    {
        for(i=0;i<N;i++)
        {
            head=insert_rear(head);
        }
          recharg(head);
    }
    return 0;
}
~~~