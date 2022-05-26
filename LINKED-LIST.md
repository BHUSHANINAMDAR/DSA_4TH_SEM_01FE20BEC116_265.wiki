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

## DOUBLY LINKED LIST

## Question number: 4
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