## 1] Left Shift - SLL
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct node
{
    int data;
    struct node *next;
} *NODE;

NODE getNODE()
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    printf("\nEnter a number : ");
    scanf("%d", &n->data);
    n->next = NULL;
    return n;
}

NODE insert_end(NODE head)
{
    NODE temp = getNODE();
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return head;
}

NODE left_shift(NODE head)
{
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = head;
    head = head->next;
    cur->next->next = NULL;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("No elements in the list.");
    else
    {
        NODE cur = head;
        printf("\nElements in the list are : ");
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

void main()
{
    int n, c, k;
    NODE head = NULL;
    while(1)
    {
        printf("\nEnter :\n1-Insert\n2-Left Shift\n3-Display\n4-Exit\n");
        scanf("%d", &c);
        switch(c)
        {
            case 1 : printf("Enter the value of n : ");
                     scanf("%d", &n);
                     for(int i=0; i<n; i++)
                         head = insert_end(head);
                     break;
            case 2 : printf("Enter the value of k : ");
                     scanf("%d", &k);
                     for(int i=0; i<k; i++)
                         head = left_shift(head);
                     break;
            case 3 : display(head);
                     break;
            case 4 : free(head);
                     exit(0);
            default : printf("Invalid Input.\n");
        }
    }
}
~~~
## 2] DLL
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode()
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    printf("Enter a number : ");
    scanf("%d", &n->data);
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_front(NODE head)
{
    NODE temp = getNode();
    if(head==NULL)
        return temp;
    temp->next = head;
    head->prev = temp;
    head = temp;
    return head;
}

NODE insert_end(NODE head)
{
    NODE temp = getNode();
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE insert_before(NODE head, int key)
{
    int flag = 0;
    NODE temp = getNode();
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur!=NULL)
    {
        if(key==cur->data)
        {
            flag = 1;
            break;
        }
        cur = cur->next;
    }
    if(flag)
    {
        temp->next = cur;
        temp->prev = cur->prev;
        cur->prev->next = temp;
        cur->prev = temp;
    }
    else
        printf("Key not found.INSERTION Failed.\n");
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        printf("Elements in the linked list : ");
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}

void main()
{
    int c, key;
    NODE head = NULL;
    while(1)
    {
        printf("\nEnter\n1.Insert Front\n2.Insert End\n3.Insert Before\n4.Display\n5.Exit\n");
        scanf("%d", &c);
        switch(c)
        {
            case 1 : head = insert_front(head);
                     break;
            case 2 : head = insert_end(head);
                     break;
            case 3 : printf("Enter the key ele : ");
                     scanf("%d", &key);
                     head = insert_before(head, key);
                     break;
            case 4 : display(head);
                     break;
            case 5 : exit(0);
                     break;
            default : printf("Invalid Input.\n");
        }
    }
}
~~~
## 3] Reverse 2 Nodes in the given DLL
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE reverse_in_groups(NODE head, int k)
{
    if(head==NULL)
        return head;
    int c = 0;
    NODE cur = head, nxt = NULL, p = NULL;
    while(cur!=NULL && c<k)             //Only next link is updated like a singly linked list
    {
        nxt  = cur->next;
        cur->next = p;
        p = cur;
        cur = nxt;
        c++;
    }
    if (nxt !=  NULL)
       head->next = reverse_in_groups(nxt, k);
    return p;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}



int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int n, k, d;
    scanf("%d %d", &n, &k);
    for(int i=0;i<n;i++)
    {
        scanf("%d", &d);
        head = insert_end(head, d);
    }
    head = reverse_in_groups(head, k);
    display(head);
    return 0;
}
~~~
## 4] Rotate DLL
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE rotate(NODE head)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = head;
    head->prev = cur;
    head = head->next;
    head->prev->next = NULL;
    head->prev = NULL;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head[50] = {NULL};
    int t, k[50];
    signed int d;
    scanf("%d", &t);
    for(int i=0; i<t; i++)
    {
        while(1)
        {
             scanf("%d", &d);
             if(d==-1)
                break;
             head[i] = insert_end(head[i], d);
        }
        scanf("%d", &k[i]);
    }
    for(int i=0; i<t; i++)
    {
        for(int j=0; j<k[i]; j++)
            head[i] = rotate(head[i]);
        display(head[i]);
    }
    return 0;
}
~~~
## 5] Merge and sort SLL
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct node
{
    int data;
    struct node *next;
} *NODE;

NODE getNODE()
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    printf("\nEnter a number : ");
    scanf("%d", &n->data);
    n->next = NULL;
    return n;
}

NODE insert_end(NODE head)
{
    NODE temp = getNODE();
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("No elements in the list.");
    else
    {
        NODE cur = head;
        printf("\nElements in the list are : ");
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

NODE merge_ll(NODE a[50], int n)
{
    NODE m_head = a[0];
    NODE cur;
    for(int i=0; i<n-1; i++)
    {
        cur = a[i];
        while(cur->next!=NULL)
            cur =cur->next;
        cur->next = a[i+1];
    }
    return m_head;
}

NODE sort_ll(NODE m_head)
{
    NODE cur = m_head;
    int n = 0, temp;
    while(cur!=NULL)
    {
        ++n;
        cur = cur->next;
    }
    for(int i=0; i<n-1; i++)
    {
        cur = m_head;
        for(int j=0; j<n-1-i; j++)
        {
            if(cur->data > cur->next->data)
            {
                temp = cur->data;
                cur->data = cur->next->data;
                cur->next->data = temp;
            }
            cur = cur->next;
        }
    }
    return m_head;
}

void main()
{
    NODE m_head;
    NODE ll_array[20];
    for(int i=0; i<20; ++i)
        ll_array[i] = NULL;
    int k, n;
    printf("\nEnter the no. of linked lists : ");
    scanf("%d", &k);
    for(int i=0; i<k; i++)
    {
        printf("\nEnter the no. of ele in list %d : ", i+1);
        scanf("%d", &n);
        for(int j=0; j<n; j++)
            ll_array[i] = insert_end(ll_array[i]);
    }
    m_head = merge_ll(ll_array, k);
    display(m_head);
    m_head = sort_ll(m_head);
    display(m_head);
}
~~~
## 6] DLL - Insert After function
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;


NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE addNode(NODE head, int pos, int data)
{
    int flag = 0, i=0;
    NODE temp = getNode(data);
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur->next!=NULL)
    {
        if(i==pos+1)
        {
            flag = 1;
            break;
        }
        cur = cur->next;
        i++;
    }
    i++;
    if(i==pos+1)
    {
        cur->next = temp;
        temp->prev = cur;
    }
    if(flag)
    {
        temp->next = cur;
        temp->prev = cur->prev;
        cur->prev->next = temp;
        cur->prev = temp;
    }
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}

int main()
{
    int n, x, p;
    scanf("%d", &n);
    NODE head = NULL;
    for(int i=0; i<n; i++)
    {
        scanf("%d", &x);
        head = insert_end(head, x);
    }
    scanf("%d %d", &p, &x);
    head = addNode(head,p,x);
    display(head);
    return 0;
}
~~~