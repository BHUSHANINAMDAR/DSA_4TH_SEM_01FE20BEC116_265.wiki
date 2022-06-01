# Evaluation - Apple Weight
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct NODE{
    int wt;
    struct NODE *next;
}*Node;

Node getNode(){
    Node n;
    n = (Node)malloc(sizeof(struct NODE));
        scanf("%d",&n->wt);
    if(n==NULL)
        printf("Memory not allocated");
    n->next = NULL;
    return n;
}

Node insertnode(Node head){
    Node n,temp;
    temp = head;
    n = getNode();
    if(head==NULL)
            return n;
    while(temp->next!=NULL)
        temp = temp->next;
    temp->next = n;
    return head;
}

Node FindNode(Node head,int N){
    Node temp,cur;
    temp = head;
    cur = head -> next;
    int sum = 0;
    for(int i = 0;i<N;i++){
        if(temp->next!=NULL && cur->next!=NULL){
            if(temp->wt%2==0||temp->wt%5==0){
                if(cur->wt%3==0){
                    printf("%d ",temp->wt);
                    sum = sum + temp->wt;
                    cur = cur->next;
                    temp = temp->next;
                }
                else{
                    cur = cur->next;
                    temp = temp->next;
                }
            }
            else{
                    cur = cur->next;
                    temp = temp->next;
            }
        }
        else{
            if(temp->wt%2==0||temp->wt%5==0){
                    printf("%d ",temp->wt);
                    sum = sum + temp->wt;
                    printf("\n%d",sum);
                    return head;
            }
            else{
                    cur = cur->next;
                    temp = temp->next;
                    printf("\n%d",sum);
                    return head;
            }
        }
    }

}


void main(){
    Node head = NULL;
    int N;
    scanf("%d",&N);
    for(int i = 0;i<N;i++){
        head = insertnode(head);
    }
    FindNode(head,N);
}

~~~