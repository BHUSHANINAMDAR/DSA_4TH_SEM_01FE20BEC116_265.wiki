# Questions on Linked List

## SINGLY LINKED LIST

## Question number: 1
### Question: You are given the pointer to the head node of a linked list and an integer to add to the list. Create a new node with the given integer. Insert this node at the tail of the linked list and return the head node of the linked list formed after inserting this new node. The given head pointer may be null, meaning that the initial list is empty.
~~~
SinglyLinkedListNode* insertNodeAtTail(SinglyLinkedListNode* head, int data) 
{
    SinglyLinkedListNode* temp = create_singly_linked_list_node(data);
    if(head==NULL)
        return temp;
    SinglyLinkedListNode* temp1 = head;
    while(temp1->next!=NULL)
        temp1 = temp1->next;
    temp1->next = temp;
    return head;

}
~~~

## Question number: 2
### Question: Given the pointer to the head node of a linked list and an integer to insert at a certain position, create a new node with the given integer as its data attribute, insert this node at the desired position and return the head node. A position of 0 indicates head, a position of 1 indicates one node away from the head and so on. The head pointer given may be null meaning that the initial list is empty.
~~~
SinglyLinkedListNode* insertNodeAtPosition(SinglyLinkedListNode* llist, int data, int position) {
    int i=0;
    SinglyLinkedListNode* temp = create_singly_linked_list_node(data);
    if(llist==NULL)
        return temp;
    else if(llist->next == NULL)
    {
        temp->next = llist;
        llist = temp;
        return llist;
    }
    else
    {
        SinglyLinkedListNode* temp1 = llist;
        SinglyLinkedListNode* prev = llist;
        while(temp1!=NULL)
        {
            if(i==position)
                break;
            i++;
            prev = temp1;
            temp1 = temp1->next;
        }   
        temp->next = temp1;
        prev->next = temp;
        return llist;
    }
}
~~~

## Question number: 3
### Question: Given a pointer to the head of a linked list, insert a new node before the head. The next value in the new node should point to head and the data value should be replaced with a given value. Return a reference to the new head of the list. The head pointer given may be null meaning that the initial list is empty.
~~~
SinglyLinkedListNode* insertNodeAtHead(SinglyLinkedListNode* llist, int data) {
    SinglyLinkedListNode* cur = create_singly_linked_list_node(data);
    if(llist == NULL)
        return cur;
    cur->next = llist;
    llist = cur;
    return llist;
}
~~~

## Question number: 4
### Question: Delete the node at a given position in a linked list and return a reference to the head node. The head is at position 0. The list may be empty after you delete the node. In that case, return a null value.
~~~
SinglyLinkedListNode* deleteNode(SinglyLinkedListNode* llist, int position) {
    SinglyLinkedListNode* temp = llist;
    if(0==position)
    {
        temp = llist;
        llist = llist->next;
        free(temp);
        return llist;
    }
    SinglyLinkedListNode* prev = llist;
    int i=0, flag=0;
    while(temp != NULL)
    {
        if(i==position)
        {
            flag = 1;
            break;
        }
        prev = temp;
        temp = temp->next;
        i++;
    }
    if(flag)
    {
        prev->next = temp->next;
        free(temp);
    }
    return llist;
}
~~~


## Question number: 5
### Question: You are given the pointer to the head node of a sorted linked list, where the data in the nodes is in ascending order. Delete nodes and return a sorted list with each distinct value in the original list. The given head pointer may be null indicating that the list is empty.
~~~
SinglyLinkedListNode* removeDuplicates(SinglyLinkedListNode* llist) {
    SinglyLinkedListNode* temp = llist;
    SinglyLinkedListNode* temp1;
    SinglyLinkedListNode* duplicate;
    while(temp!=NULL && temp->next!=NULL)
    {
        temp1 = temp;
        while(temp1->next != NULL)
        {
            if(temp->data == temp1->next->data)
            {
                duplicate = temp1->next;
                temp1->next = temp1->next->next;
                free(duplicate);
            }
            else
                temp1 = temp1->next;
        }
        temp = temp->next;
    }
    return llist;
}
~~~


## Question number: 6
### Question: You have two strings of lowercase English letters. You can perform two types of operations on the first string:
Append a lowercase English letter to the end of the string.
Delete the last character of the string. Performing this operation on an empty string results in an empty string.
Given an integer, , and two strings,  and , determine whether or not you can convert  to  by performing exactly  of the above operations on . If it's possible, print Yes. Otherwise, print No.
~~~
#include <assert.h>
#include <ctype.h>
#include <limits.h>
#include <math.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

char* readline();
char* ltrim(char*);
char* rtrim(char*);

int parse_int(char*);

/*
 * Complete the 'appendAndDelete' function below.
 *
 * The function is expected to return a STRING.
 * The function accepts following parameters:
 *  1. STRING s
 *  2. STRING t
 *  3. INTEGER k
 */

/*
 * To return the string from the function, you should either do static allocation or dynamic allocation
 *
 * For example,
 * char* return_string_using_static_allocation() {
 *     static char s[] = "static allocation of string";
 *
 *     return s;
 * }
 *
 * char* return_string_using_dynamic_allocation() {
 *     char* s = malloc(100 * sizeof(char));
 *
 *     s = "dynamic allocation of string";
 *
 *     return s;
 * }
 *
 */
char* appendAndDelete(char* s, char* t, int k) {
    int i, j, a=0, n1 = strlen(s), n2 = strlen(t);
    if(n1>n2)
        i=n1;
    else
        i=n2;
    for(j=0; j<i; j++)
    {
       if(*(s+j)==*(t+j))
            a++;
        else
            break;
    }
    if(k>=n1+n2)
        return "Yes\n";
    if(k>=(n1+n2-2*a) && (k-(n1+n2-2*a))%2==0)
        return "Yes\n";
    return "No\n";
}

int main()
{
    FILE* fptr = fopen(getenv("OUTPUT_PATH"), "w");

    char* s = readline();

    char* t = readline();

    int k = parse_int(ltrim(rtrim(readline())));

    char* result = appendAndDelete(s, t, k);

    fprintf(fptr, "%s\n", result);

    fclose(fptr);

    return 0;
}

char* readline() {
    size_t alloc_length = 1024;
    size_t data_length = 0;

    char* data = malloc(alloc_length);

    while (true) {
        char* cursor = data + data_length;
        char* line = fgets(cursor, alloc_length - data_length, stdin);

        if (!line) {
            break;
        }

        data_length += strlen(cursor);

        if (data_length < alloc_length - 1 || data[data_length - 1] == '\n') {
            break;
        }

        alloc_length <<= 1;

        data = realloc(data, alloc_length);

        if (!data) {
            data = '\0';

            break;
        }
    }

    if (data[data_length - 1] == '\n') {
        data[data_length - 1] = '\0';

        data = realloc(data, data_length);

        if (!data) {
            data = '\0';
        }
    } else {
        data = realloc(data, data_length + 1);

        if (!data) {
            data = '\0';
        } else {
            data[data_length] = '\0';
        }
    }

    return data;
}

char* ltrim(char* str) {
    if (!str) {
        return '\0';
    }

    if (!*str) {
        return str;
    }

    while (*str != '\0' && isspace(*str)) {
        str++;
    }

    return str;
}

char* rtrim(char* str) {
    if (!str) {
        return '\0';
    }

    if (!*str) {
        return str;
    }

    char* end = str + strlen(str) - 1;

    while (end >= str && isspace(*end)) {
        end--;
    }

    *(end + 1) = '\0';

    return str;
}

int parse_int(char* str) {
    char* endptr;
    int value = strtol(str, &endptr, 10);

    if (endptr == str || *endptr != '\0') {
        exit(EXIT_FAILURE);
    }

    return value;
}
~~~


## Question number: 7
### Question: Given the pointer to the head node of a linked list, change the next pointers of the nodes so that their order is reversed. The head pointer given may be null meaning that the initial list is empty.
~~~
SinglyLinkedListNode* reverse(SinglyLinkedListNode* llist) {
    if((llist == NULL)||(llist->next == NULL))
        return llist;
    else
    {
        SinglyLinkedListNode* prev = llist;
        SinglyLinkedListNode* temp = llist->next;
        llist->next = NULL;
        while(temp!=NULL)
        {
            SinglyLinkedListNode* next = temp->next;
            temp->next = prev;
            prev = temp;
            temp = next;
        }
        return prev;
    }
}
~~~



## DOUBLY LINKED LIST

## Question number: 1
### Question: You will be given n strings. You have to create a doubly linked list and then insert the given strings into it. After Insertion, You have to perform 'Q' queries. In each query, you will be provided with a string, your task is to delete the given string from the doubly linked list. After performing all the queries, your task is print the final Doubly linked list.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    char data[25];
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(char m[25])
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    strcpy(n->data, m);
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, char m[25])
{
    NODE temp = getNode(m);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE delete(NODE head, char match[25])
{
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur!=NULL)
    {
        if(!(strcmp(cur->data,match)))
            break;
        cur = cur->next;
    }
    if(cur->next==NULL)
        cur->prev->next = NULL;
    else
    {
        cur->prev->next = cur->next;
        cur->next->prev = cur->prev;
    }
    free(cur);
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty!\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%s ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int n, e;
    char a[25];
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%s", a);
        head = insert_end(head,a);
    }
    scanf("%d", &e);
    for(int i=0; i<e; i++)
    {
        scanf("%s", a);
        head = delete(head, a);
    }
    display(head);
    return 0;
}
~~~

## Question number: 2
### Question: Reverse in Groups (100 Marks) You will be provided with N Numbers and an Integer K. You have to create a doubly linked list and then insert the given numbers into it. After Insertion, You have to reverse the newly formed Doubly Linked List in the Groups of Size 'K'. N will always be an Integral Multiple of K. Explanation First Group = (10, 20) -> (20, 10)
Second Group = (30, 40) -> (40, 30) Third Group = (50, 60) -> (60, 50)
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

## Question number: 3
### Question: You will be given n strings.You have to create a doubly linked list and then insert the given strings into it. After Insertion, You have to perform 'Q' queries. In each query, you will be provided with a string, your task is to delete the given string from the doubly linked list. After performing all the queries, your task is print the final Doubly linked list.
~~~
#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    char data[25];
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(char d[25])
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //scanf("%d", &n->data);
    strcpy(n->data, d);
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, char d[25])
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

NODE delete(NODE head, char key[25])
{
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur!=NULL)
    {
        if(!(strcmp(cur->data,key)))
            break;
        cur = cur->next;
    }
    if(cur->next==NULL)
        cur->prev->next = NULL;
    else
    {
        cur->prev->next = cur->next;
        cur->next->prev = cur->prev;
    }
    free(cur);
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        //printf("Elements in the linked list : ");
        while(cur!=NULL)
        {
            printf("%s ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int n, q;
    char d[25];
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%s", d);
        head = insert_end(head,d);
    }
    scanf("%d", &q);
    for(int i=0; i<q; i++)
    {
        scanf("%s", d);
        head = delete(head, d);
    }
    display(head);
    return 0;
}
~~~

## Question number: 4
### Question: You’re given a doubly-linked list with N nodes, where each node deviates at max K position from its position in the sorted list. Your task is to sort this given doubly linked list. For Example : Let us consider K is 3, an element at position 4 in the sorted doubly linked list, can be at positions 1, 2, 3, 4, 5, 6, 7 in the given linked list because the absolute difference of all these indices with 4 is at most 3. 
Note : All elements are distinct.
A doubly linked list is a type of linked list that is bidirectional, that is, it can be traversed in both directions, forward and backward.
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

NODE getNode(int data)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    n->data = data;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE sort(NODE head, int k)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE temp1, temp2, temp3;
    for(NODE i = head->next; i!=NULL; i=i->next)
    {
        NODE j = i;
        while(j->prev!=NULL && j->prev->data>j->data)
        {
            temp1 = j->prev->prev;
            temp2 = j->prev;
            temp3 = j->next;
            j->prev->next = temp3;
            j->prev->prev = j;
            j->prev = temp1;
            j->next = temp2;
            if(temp1 != NULL)
                temp1->next = j;
            if(temp3 != NULL)
                temp3->prev = temp2;
        }
        if(j->prev == NULL)  //resetting the head if j->prev = NULL
            head = j;
    }
    return head;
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
        printf("%d", -1);
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int t, k;
    signed int d;
    scanf("%d", &t);
    scanf("%d", &k);
    while(1)
    {
        scanf("%d", &d);
        if(d==-1)
            break;
        head = insert_end(head,d);
    }
    head = sort(head,k);
    display(head);
    return 0;
}
~~~

## Question number: 5
### Question: You are given a doubly-linked list with 'N' nodes, rotate the linked list counter-clockwise by 'K' nodes. 'K' is a positive integer and is smaller than the number of nodes in the linked list, that is 'N'.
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

## Question number: 6
### Question:Given a doubly linked list containing N nodes, the task is to delete all the even nodes from the list.
![imgbb](https://user-images.githubusercontent.com/83582194/170549999-93fe26a7-d2c1-40d4-907e-607386864df3.png)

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

NODE delete_even(NODE head)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE cur = head, temp = NULL;
    while(cur!=NULL)
    {
        temp = cur;
        cur = cur->next;
        if(temp->data%2==0)
        {
            if(temp->next==NULL)
                temp->prev->next  = NULL;
            else
            {
                temp->next->prev = temp->prev;
                temp->prev->next = temp->next;
            }
            free(temp);
        }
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

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    signed int d;
    while(1)
    {
        scanf("%d", &d);
        if(d==-1)
            break;
        head = insert_end(head, d);
    }
    head = delete_even(head);
    display(head);
    return 0;
}
~~~


## Question number: 7
### Question: You are given a sorted doubly linked list of size N, consisting of positive integers, and also provided a number K. Your task is to find out whether there exists a pair in the doubly linked list with sum K or not. If there exists a pair then you can return TRUE else return FALSE. Explanation for sample output 1 (i) For the first doubly linked list [1,2,3,4,9] there exists a pair (1,3) with a sum equal to 4. (ii) For the second doubly linked list, there is no pair with a sum equal to 10. (iii) For the third doubly linked list there exists a pair (3,4) with a sum equal to 7. Explanation for sample output 2 (i) For the first doubly linked list, there is no pair with a sum equal to 20. (ii) For the second doubly linked list there exists a pair (1,1) with a sum equal to 2. (iii) For the third doubly linked list, there is no pair with a sum equal to 5.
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

int pairSum(NODE head, int x)
{
    NODE left = head;
    NODE right = head;
    int flag = 0;
    while(right->next!=NULL)
        right = right->next;
    while(right->next!=left && left!=right)
    {
        printf("%d %d\n", left->data, right->data);
        if((left->data + right->data)==x)
        {
            flag = 1;
            left = left->next;
            right = right->prev;
        }
        else
        {
            if((left->data+right->data)<x)
                left = left->next;
            else
                right = right->prev;
        }
    }
    return flag;
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */

    NODE head[50] = {NULL};
    int t, k[50], x;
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
        x = pairSum(head[i],k[i]);
        if(x == 1)
            printf("Yes\n");
        else
            printf("No\n");
    }
    return 0;
}
~~~

## Question number: 8
### Question: Given a doubly-linked list, a position p, and an integer x. The task is to add a new node with value x at the position just after pth node in the doubly linked list.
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
