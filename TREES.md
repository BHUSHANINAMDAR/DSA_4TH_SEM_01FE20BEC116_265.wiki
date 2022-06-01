# QUESTIONS ON TREES

## QUESTION NUMBER: 01
### QUESTION: DESIGN A BINARY TREE
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

void display_postorder(tree root)
{
    if(root==NULL)
        return;
    display_postorder(root->left);
    display_postorder(root->right);
    printf("%d\t", root->data);
}

void delete_tree(tree root)
{
    if(root!=NULL)
    {
        delete_tree(root->left);
        delete_tree(root->right);
        free(root);
    }
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    printf("\n\nPost Order Display\n");
    display_postorder(root);
    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    search(root,d);
    delete_tree(root);
    return 0;
}
~~~

## QUESTION NUMBER: 02
### QUESTION: DESIGN A BINARY TREE WITH AN ALTERNATE METHOD
~~~
#include <stdio.h>
#include <stdlib.h>

struct node {
  int key;
  struct node *left, *right;
};

struct node *newNode(int item)
{
  struct node *temp = (struct node *)malloc(sizeof(struct node));
  temp->key = item;
  temp->left = temp->right = NULL;
  return temp;
}

void inorder(struct node *root)
{
    if(root != NULL)
    {
      inorder(root->left);
      printf("%d -> ", root->key);
      inorder(root->right);
    }
}

struct node *insert(struct node *node, int key)
{
  if (node == NULL)
    return newNode(key);
  if (key < node->key)
    node->left = insert(node->left, key);
  else
    node->right = insert(node->right, key);
  return node;
}

struct node *minValueNode(struct node *node)
{
  struct node *current = node;
  while (current && current->left != NULL)
    current = current->left;
  return current;
}

struct node *deleteNode(struct node *root, int key)
{
  if (root == NULL)
    return root;
  if (key < root->key)
    root->left = deleteNode(root->left, key);
  else if (key > root->key)
    root->right = deleteNode(root->right, key);
  else
  {
    if (root->left == NULL)
    {
      struct node *temp = root->right;
      free(root);
      return temp;
    }
    else if (root->right == NULL)
    {
      struct node *temp = root->left;
      free(root);
      return temp;
    }
    struct node *temp = minValueNode(root->right);
    root->key = temp->key;
    root->right = deleteNode(root->right, temp->key);
  }
  return root;
}


int main() {
  struct node *root = NULL;
  int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
  printf("Inorder traversal: ");
  inorder(root);
  printf("\nAfter deleting 10\n");
  root = deleteNode(root, d);
  printf("Inorder traversal: ");
  inorder(root);
}
~~~

## QUESTION NUMBER: 03
### QUESTION: DESIGN A BST TO COUNT THE NUMBER OF NODES
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int left_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->left;
    }
    return ht;
}

int right_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->right;
    }
    return ht;
}

int no_of_nodes(tree root)
{
    if(root==NULL)
        return 0;
    int lh = left_height(root);
    int rh = right_height(root);
    if(rh==lh)
        return (1<<lh)-1;
    return (1 + no_of_nodes(root->left) + no_of_nodes(root->right));
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, n_nodes;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    n_nodes = no_of_nodes(root);
    printf("\n\nTotal No. Of Nodes = %d\n", n_nodes);
    return 0;
}
~~~

## QUESTION NUMBER: 04
### QUESTION: DESIGN AN AVL TREE
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct avl_tree
{
    int data;
    int height;
    struct avl_tree *left;
    struct avl_tree *right;
}*tree;

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

int getBalanceFactor(tree n)
{
    if(n==NULL)
        return 0;
    return (height(n->left) - height(n->right));
}

tree leftRotate(tree x)
{
    tree y = x->right;
    tree z = y->left;
    y->left = x;
    x->right = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree rightRotate(tree x)
{
    tree y = x->left;
    tree z = y->right;
    y->right = x;
    x->left = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree newnode(int value)
{
    tree node = (tree)malloc(sizeof(struct avl_tree));
    node->data = value;
    node->height = 0;
    node->left = node->right = NULL;
    return node;
}

tree insert(tree root, int value)
{
    tree node = newnode(value);
    if(root==NULL)
        return node;
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
        root->right = insert(root->right, value);
    else
        return root;

    root->height = height(root);
    int bFactor = getBalanceFactor(root);

    if(bFactor>1 && value<root->left->data)
        return rightRotate(root);
    if(bFactor<-1 && value>root->right->data)
        return leftRotate(root);
    if(bFactor>1 && value>root->left->data)
    {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }
    if(bFactor<-1 && value<root->right->data)
    {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }
    return root;
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    return 0;
}
~~~

## QUESTION NUMBER: 04
### QUESTION: DESIGN AN AVL TREE
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct avl_tree
{
    int data;
    int height;
    struct avl_tree *left;
    struct avl_tree *right;
}*tree;

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

int getBalanceFactor(tree n)
{
    if(n==NULL)
        return 0;
    return (height(n->left) - height(n->right));
}

tree leftRotate(tree x)
{
    tree y = x->right;
    tree z = y->left;
    y->left = x;
    x->right = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree rightRotate(tree x)
{
    tree y = x->left;
    tree z = y->right;
    y->right = x;
    x->left = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree newnode(int value)
{
    tree node = (tree)malloc(sizeof(struct avl_tree));
    node->data = value;
    node->height = 0;
    node->left = node->right = NULL;
    return node;
}

tree insert(tree root, int value)
{
    tree node = newnode(value);
    if(root==NULL)
        return node;
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
        root->right = insert(root->right, value);
    else
        return root;

    root->height = height(root);
    int bFactor = getBalanceFactor(root);

    if(bFactor>1 && value<root->left->data)
        return rightRotate(root);
    if(bFactor<-1 && value>root->right->data)
        return leftRotate(root);
    if(bFactor>1 && value>root->left->data)
    {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }
    if(bFactor<-1 && value<root->right->data)
    {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }
    return root;
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    return 0;
}
~~~

## QUESTION NUMBER: 05
### QUESTION: COUNT THE NUMBER OF NODES USING TREES
~~~
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int info;
    struct node *left, *right;
};
struct node *createnode(int key)
{
    struct node *newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}
static int count = 0;
int countnodes(struct node *root)
{
    if(root != NULL)
    {
        countnodes(root->left);
        count++;
        countnodes(root->right);
    }
    return count;
}
int main()
{
    struct node *newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);

    printf("Number of nodes in tree 1 = %d ",countnodes(newnode));
    printf("\n");
    count = 0;

    struct node *node = createnode(1);
    node->right = createnode(2);
    node->right->right = createnode(3);
    node->right->right->right = createnode(4);
    node->right->right->right->right = createnode(5);

    printf("Number of nodes in tree 2 = %d ",countnodes(node));
    printf("\n");
    count = 0;

    struct node *root = createnode(15);

    printf("Number of nodes in tree 3 = %d",countnodes(root));
    return 0;
}
~~~

##QUESTION NUMBER: 06
###QUESTION: CODE TO FIND THE SUM OF NUMBERS USING TREES
~~~
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int info;
    struct node *left, *right;
};
struct node *createnode(int key)
{
    struct node *newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}
int sumofnodes(struct node *root)
{
    int rightsubtree, leftsubtree, sum = 0;
    if(root != NULL)
    {
        leftsubtree = sumofnodes(root->left);
        rightsubtree = sumofnodes(root->right);
        sum = (root->info) + leftsubtree + rightsubtree;
        return sum;
    }
}

int main()
{

    struct node *newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);

    printf("Sum of nodes in tree 1 = %d", sumofnodes(newnode));
    printf("\n");

    struct node *node = createnode(1);
    node->right = createnode(2);
    node->right->right = createnode(3);
    node->right->right->right = createnode(4);
    node->right->right->right->right = createnode(5);

    printf("Sum of nodes in tree 2 = %d", sumofnodes(node));
    printf("\n");


    struct node *root = createnode(15);

    printf("Sum of nodes in tree 3 = %d", sumofnodes(root));
    printf("\n");
    return 0;
}
~~~

##QUESTION NUMBER: 07
###QUESTION: DESIGN A TREE TO FIND HEIGHT AND DEPTH 
~~~
#include <stdio.h>
#include <stdlib.h>

struct node {
	int data;
	struct node* left;
	struct node* right;
};

int maxDepth(struct node* node)
{
	if (node == NULL)
		return -1;
	else {

		int lDepth = maxDepth(node->left);
		int rDepth = maxDepth(node->right);

		if (lDepth > rDepth)
			return (lDepth + 1);
		else
			return (rDepth + 1);
	}
}
struct node* newNode(int data)
{
	struct node* node
		= (struct node*)malloc(sizeof(struct node));
	node->data = data;
	node->left = NULL;
	node->right = NULL;

	return (node);
}

int main()
{
	struct node* root = newNode(1);

	root->left = newNode(2);
	root->right = newNode(3);
	root->left->left = newNode(4);
	root->left->right = newNode(5);

	printf("Height of tree is %d", maxDepth(root));

	getchar();
	return 0;
}

~~~

##QUESTION NUMBER: 08
###QUESTION: DESIGN A BALANCING TREE
~~~
#include <stdio.h>

    #include <stdlib.h>

    struct btnode

    {

        int value;

        struct btnode *l;

        struct btnode *r;

    };

    typedef struct btnode N;

    N* bst(int arr[], int first, int last);

    N* new(int val);

    void display(N *temp);

    int main()

    {

        int arr[] = {10, 20, 30, 40, 60, 80, 90};

        N *root = (N*)malloc(sizeof(N));

        int n = sizeof(arr) / sizeof(arr[0]), x;

        printf("Given sorted array is\n");

        for (x = 0;x < n;x++)

            printf("%d\t", arr[x]);

        root = bst(arr, 0, n - 1);

        printf("\n The preorder traversal of binary search tree is as follows\n");

        display(root);

        printf("\n");

        return 0;

    }

    N* new(int val)

    {

        N* node = (N*)malloc(sizeof(N));

        node->value = val;

        node->l = NULL;

        node->r  =  NULL;

        return node;

    }

    N* bst(int arr[], int first, int last)

    {

        int mid;

        N* temp = (N*)malloc(sizeof(N));

        if (first > last)

            return NULL;

        mid = (first + last) / 2;

        temp = new(arr[mid]);

        temp->l = bst(arr, first, mid - 1);

        temp->r = bst(arr, mid + 1, last);

        return temp;

    }

    void display(N *temp)

    {

        printf("%d->", temp->value);

        if (temp->l != NULL)

            display(temp->l);

        if (temp->r != NULL)

            display(temp->r);

    }

~~~

##QUESTION NUMBER: 09
###QUESTION: DESIGN A TREE TO BINARY TO BINARY SEARCH
~~~

#include <stdio.h>
#include <stdlib.h>

struct node
{
    int info;
    struct node* left, *right;
};

int data[100];
int i = 0;

struct node* createnode(int key)
{
    struct node* newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;

    return(newnode);
}

int count(struct node *n)
{
    int c = 1;

    if (n == NULL)
        return 0;
    else
    {
        c += count(n->left);
        c += count(n->right);
        return c;
    }
}
void binarytoarray(struct node * root, int data[], int *ptr)
{
    if(root != NULL)
    {
    binarytoarray(root->left, data, ptr);
    data[*ptr] = root->info;
    (*ptr)++;
    binarytoarray(root->right, data, ptr);
    }
}
void arraytobst(int *arr, struct node *root, int *index)
{
    if(root != NULL)
    {
        arraytobst(arr, root->left, index);
        root->info = arr[i++];
        arraytobst(arr, root->right, index);
    }
}

int compare(const void *a, const void *b)
{
    return *(int*)a-*(int*)b;
}

void inorder(struct node *root)
{
    if(root !=NULL)
    {
        inorder(root->left);
        printf("%d\t",root->info);
        inorder(root->right);
    }
}

void binary_to_bst(struct node *root)
{
    int n, i;

    if (root == NULL)
        return;
    n = count(root);
    i = 0;
    binarytoarray(root, data, &i);
    qsort(&data, n, sizeof(data[0]), compare);
    i = 0;
    arraytobst(data, root, &i);
}


int main()
{
    int flag = 0;
    struct node *newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);


    printf("Inorder traversal of Input Binary Tree is\n");
    inorder(newnode);
    binary_to_bst(newnode);
    printf("\nInorder traversal of the converted Binary Search Tree is\n");
    inorder(newnode);
    return 0;
}
~~~

##QUESTION NUMBER: 010
###QUESTION: DESIGN A TREE TO FIND A PARTICULAR ELEMENT 
~~~
#include <stdio.h>
#include <malloc.h>


struct btnode
{
    int value;
    struct btnode *l;
    struct btnode *r;
};

struct btnode *root = NULL;
int flag;

void in_order_traversal(struct btnode *);
void in_order_search(struct btnode *,int);
struct btnode *newnode(int);

void main()
{
    int search_val;
    root = newnode(50);
    root->l = newnode(20);
    root->r = newnode(30);
    root->l->l = newnode(70);
    root->l->r = newnode(80);
    root->l->l->l = newnode(10);
    root->l->l->r = newnode(40);
    root->l->r->r = newnode(60);

    printf("The elements of Binary tree are:");
    in_order_traversal(root);
    printf("Enter the value to be searched:");
    scanf("%d", &search_val);
    in_order_search(root, search_val);
    if (flag==0)
    {
        printf("Element not present in the binary tree\n");
    }
}

struct btnode* newnode(int value)
{
    struct btnode *temp = (struct btnode *)malloc(sizeof(struct btnode));
    temp->value = value;
    temp->l = NULL;
    temp->r = NULL;
    return temp;
}


void in_order_traversal(struct btnode *p)
{
    if (!p)
    {
        return;
    }
    in_order_traversal(p->l);
    printf("%d->", p->value);
    in_order_traversal(p->r);
}

void in_order_search(struct btnode *p, int val)
{
    if (!p)
    {
        return;
    }
    in_order_search(p->l, val);
    if(p->value == val)
    {
        printf("\nElement present in the binary tree.\n");
        flag = 1;
    }
    in_order_search(p->r, val);
}
~~~

##QUESTION NUMBER: 11
###QUESTION: DESIGN A TREE TO INSERT A NODE 
~~~

#include <stdio.h>
#include <stdlib.h>

struct node {
	int key;
	struct node *left, *right;
};

struct node* newNode(int item)
{
	struct node* temp
		= (struct node*)malloc(sizeof(struct node));
	temp->key = item;
	temp->left = temp->right = NULL;
	return temp;
}

void inorder(struct node* root)
{
	if (root != NULL) {
		inorder(root->left);
		printf("%d \n", root->key);
		inorder(root->right);
	}
}


struct node* insert(struct node* node, int key)
{
	if (node == NULL)
		return newNode(key);

	if (key < node->key)
		node->left = insert(node->left, key);
	else if (key > node->key)
		node->right = insert(node->right, key);

	return node;
}


int main()
{

	struct node* root = NULL;
	root = insert(root, 50);
	insert(root, 30);
	insert(root, 20);
	insert(root, 40);
	insert(root, 70);
	insert(root, 60);
	insert(root, 80);
	inorder(root);

	return 0;
}

~~~

##QUESTION NUMBER: 12 
###QUESTION: DESIGN A TREE TO DELETE A NODE 
~~~
#include<stdio.h>
#include<stdlib.h>

struct node {
    int key;
    struct node *left, *right;
};
struct node *newNode(int item) {
    struct node *temp = (struct node *) malloc(sizeof(struct node));
    temp->key = item;
    temp->left = temp->right = NULL;
    return temp;
}
void inorder(struct node *root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

struct node* insert(struct node* node, int key)
 {
    if (node == NULL)
        return newNode(key);


    if (key < node->key)
        node->left = insert(node->left, key);
    else
        node->right = insert(node->right, key);


    return node;
}



struct node * minValueNode(struct node* node) {
    struct node* current = node;

    while (current->left != NULL)
        current = current->left;

    return current;
}


struct node* deleteNode(struct node* root, int key) {

    if (root == NULL)
        return root;


    if (key < root->key)
        root->left = deleteNode(root->left, key);

    else if (key > root->key)
        root->right = deleteNode(root->right, key);


    else {
        if (root->left == NULL) {
            struct node *temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            struct node *temp = root->left;
            free(root);
            return temp;
        }


        struct node* temp = minValueNode(root->right);


        root->key = temp->key;


        root->right = deleteNode(root->right, temp->key);
    }
    return root;
}

int main() {

    struct node *root = NULL;
    root = insert(root, 50);
    root = insert(root, 30);
    root = insert(root, 20);
    root = insert(root, 40);
    root = insert(root, 70);
    root = insert(root, 60);
    root = insert(root, 80);

    printf("Inorder traversal of the given tree \n");
    inorder(root);

    printf("\nDelete 20\n");
    root = deleteNode(root, 20);
    printf("Inorder traversal of the modified tree \n");
    inorder(root);

    printf("\nDelete 30\n");
    root = deleteNode(root, 30);
    printf("Inorder traversal of the modified tree \n");
    inorder(root);

    printf("\nDelete 50\n");
    root = deleteNode(root, 50);
    printf("Inorder traversal of the modified tree \n");
    inorder(root);

    return 0;
}

~~~

##QUESTION NUMBER: 13
###QUESTION: DESIGN A TREE TO FIND A GIVEN ELEMENT
~~~
#include <stdio.h>
#include <stdlib.h>

struct TreeNode {
    int data;
    struct TreeNode *leftChildNode;
    struct TreeNode *rightChildNode;
};

typedef struct TreeNode node;
node *rootNode = NULL;

void insertNode(int i, node **n) {
    if (*n == NULL) {
        (*n) = (node*)malloc(sizeof(node));
        (*n)->leftChildNode = NULL;
        (*n)->rightChildNode = NULL;
        (*n)->data = i;
    }
    else if ((*n)->data == i)
        printf("\nThis value already exists in the tree!");
    else if (i > (*n)->data)
        insertNode(i, &((*n)->rightChildNode));
    else
        insertNode(i, &((*n)->leftChildNode));
}

void searchNode(int i, node **n) {
    if (*n == NULL)
        printf("\nValue does not exist in tree!");
    else if((*n)->data == i)
        printf("\nValue found!");
    else if(i > (*n)->data)
        searchNode(i, &((*n)->rightChildNode));
    else
        searchNode(i, &((*n)->leftChildNode));
}

int main()
{
    int ch, num, num1;
    do {
        printf("\nSelect a choice from the menu below.");
        printf("\n1. Insert a node.");
        printf("\n2. Search for a node.");
        printf("\nChoice: ");
        scanf("%d", &ch);
        switch(ch) {
        case 1:
            printf("\nEnter an element: ");
            scanf("%d", &num);
            insertNode(num, &rootNode);
            break;
        case 2:
            printf("\nEnter the element to be searched for: ");
            scanf("%d", &num);
            searchNode(num, &rootNode);
            break;
        default:
           exit(0);
        }
        printf("\nIf you want to return to the menu, press 1.");
        printf("\nChoice: ");
        scanf("%d", &num);
    } while(num == 1);
    return 0;
}

~~~

##QUESTION NUMBER: 14
###QUESTION: DESIGN A TREE TO SEARCH IN BST
~~~
#include<stdio.h>
#include<stdlib.h>
struct node
{
    int info;
	struct node*left;
	struct node*right;
};
typedef struct node BST;
BST *LOC, *PAR;
void search(BST *root, int item)
{
    BST *save,*ptr;
    if (root == NULL)
    {
        LOC = NULL;
        PAR=NULL;
    }
    if (item == root -> info)
    {
    LOC = root;
    PAR = NULL;
    return;
    }
    if (item < root->info)
    {
        save = root;
        ptr = root->left;
    }
    else
    {
        save = root;
        ptr = root -> right;
    }
    while( ptr != NULL)
    {
        if (ptr -> info == item)
        {
            LOC = ptr;
            PAR = save;
            return;
        }
        if(item < ptr->info)
        {
            save = ptr;
            ptr = ptr->left;
        }
        else
        {
            save = ptr;
            ptr = ptr->right;
        }
    }
    LOC = NULL;
    PAR = save;
    return;
}

struct node* findmin(struct node*r)
{
	if (r == NULL)
		return NULL;
	else if (r->left!=NULL)
		return findmin(r->left);
	else if (r->left == NULL)
		return r;
}
struct node*insert(struct node*r, int x)
{
	if (r == NULL)
	{
            r = (struct node*)malloc(sizeof(struct node));
            r->info = x;
            r->left = r->right = NULL;
            return r;
	}
	else if (x < r->info)
            r->left = insert(r->left, x);
	else if (x > r->info)
            r->right = insert(r->right, x);
	return r;
}

struct node* del(struct node*r, int x)
{
	struct node *t;
	if(r == NULL)
		printf("\nElement not found");
	else if (x < r->info)
            r->left = del(r->left, x);
	else if (x > r->info)
            r->right = del(r->right, x);
	else if ((r->left != NULL) && (r->right != NULL))
	{
            t = findmin(r->right);
            r->info = t->info;
            r->right = del(r->right, r->info);
	}
	else
	{
            t = r;
            if (r->left == NULL)
                r = r->right;
            else if (r->right == NULL)
                r = r->left;
            free(t);
	}
	return r;
}


int main()
{
    struct node* root = NULL;
    int x, c = 1, z;
    int element;
    char ch;
    printf("\nEnter an element: ");
    scanf("%d", &x);
    root = insert(root, x);
    printf("\nDo you want to enter another element :y or n");
    scanf(" %c",&ch);
    while (ch == 'y')
    {
        printf("\nEnter an element:");
        scanf("%d", &x);
        root = insert(root,x);
        printf("\nPress y or n to insert another element: y or n: ");
        scanf(" %c", &ch);
    }
    while(1)
    {
        printf("\n1 Insert an element ");
        printf("\n2 Delete an element");
        printf("\n3 Search for an element ");
        printf("\n4 Exit ");
        printf("\nEnter your choice: ");
        scanf("%d", &c);
        switch(c)
        {
            case 1:
                printf("\nEnter the item:");
                scanf("%d", &z);
                root = insert(root,z);
                break;
            case 2:
                printf("\nEnter the info to be deleted:");
                scanf("%d", &z);
                root = del(root, z);
		break;
            case 3:
                printf("\nEnter element to be searched:  ");
                scanf("%d", &element);
                search(root, element);
                if(LOC != NULL)
                    printf("\n%d Found in Binary Search Tree !!\n",element);
                else
                    printf("\nIt is not present in Binary Search Tree\n");
                break;
            case 4:
                printf("\nExiting...");
		return;
            default:
                printf("Enter a valid choice: ");

        }
    }
    return 0;
    }
~~~

##QUESTION NUMBER: 15
###QUESTION: DESIGN A TREE TO SEARCH IN RECURSION
~~~
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int info;
    struct node *left, *right;
};
struct node *createnode(int key)
{
    struct node *newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}
int search(struct node *head, int key)
{
    while (head != NULL)
    {
        if (key > head->info)
        {
            return search(head->right, key);
        }
        else if (key < head->info)
        {
            return search(head->left, key);
        }
        else
        {
            return 1;
        }
    }
    return 0;
}


int main()
{
    int flag = 0;
    struct node *newnode = createnode(25);
    newnode->left = createnode(17);
    newnode->right = createnode(35);
    newnode->left->left = createnode(13);
    newnode->left->right = createnode(19);
    newnode->right->left = createnode(27);
    newnode->right->right = createnode(55);

    flag = search(newnode,15);
    if (flag)
    {
        printf("Key %d found in tree 1 \n", 15);
    }
    else
    {
        printf("Key %d not found in tree 1\n", 15);
    }

    struct node *node = createnode(1);
    node->right = createnode(2);
    node->right->right = createnode(3);
    node->right->right->right = createnode(4);
    node->right->right->right->right = createnode(5);

    flag = search(node,4);
    if (flag)
    {
        printf("Key %d found in tree 2\n", 4);
    }
    else
    {
        printf("Key %d not found in tree 2\n", 4);
    }

    struct node *root = createnode(15);


    flag = search(root,15);
    if (flag)
    {
        printf("Key %d found in tree 3 \n", 15);
    }
    else
    {
       	printf("Key %d not found in tree 3\n", 15);
    }
    return 0;
}

~~~

##QUESTION NUMBER: 16
###QUESTION: DESIGN A TREE TO DETERMINE WHETHER A GIVEN NUMBER IS SMALL OR LARGE
~~~
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int info;
    struct node *left, *right;
};
struct node *createnode(int key)
{
    struct node *newnode = (struct node*)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}
void inorder(struct node *root)
{
    if(root != NULL)
    {
        inorder(root->left);
        printf(" %d ",root->info);
        inorder(root->right);
    }
}
void smallest(struct node *root)
{
    while(root != NULL && root->left != NULL)
    {
        root = root->left;
    }
    printf("\nSmallest value is %d\n", root->info);
}
void largest(struct node *root)
{
    while (root != NULL && root->right != NULL)
    {
        root = root->right;
    }
    printf("\nLargest value is %d", root->info);
}

int main()
{

    struct node *newnode = createnode(25);
    newnode->left = createnode(17);
    newnode->right = createnode(35);
    newnode->left->left = createnode(13);
    newnode->left->right = createnode(19);
    newnode->right->left = createnode(27);
    newnode->right->right = createnode(55);

    printf("Inorder traversal of tree 1 :");
    inorder(newnode);
    largest(newnode);
    smallest(newnode);


    struct node *node = createnode(1);
    node->right = createnode(2);
    node->right->right = createnode(3);
    node->right->right->right = createnode(4);
    node->right->right->right->right = createnode(5);

    printf("\nInorder traversal of tree 2 :");
    inorder(node);
    largest(node);
    smallest(node);


    struct node *root = createnode(15);

    printf("\nInorder traversal of tree 3 :");
    inorder(root);
    largest(root);
    smallest(root);
    return 0;
}

~~~

##QUESTION NUMBER: 17
###QUESTION: DESIGN AN ALTERNATE METHOD TO GET TREE TO SEARCH IN BST
~~~
#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node* left;
    struct node* right;
};

static struct node *prev = NULL;

/*Function to check whether the tree is BST or not*/
int is_bst(struct node* root)
{
    if (root)
    {
        if (!is_bst(root->left)) //moves towards the leftmost child of the tree and checks for the BST
            return 0;
        if (prev != NULL && root->data <= prev->data)
            return 0;
        prev = root;
        return is_bst(root->right);    //moves the corresponding right child of the tree and checks for the BST
    }
    return 1;
}

struct node* newNode(int data)
{
    struct node* node = (struct node*)malloc(sizeof(struct node));
    node->data = data;
    node->left = NULL;
    node->right = NULL;

    return(node);
}

int main()
{
  /*
    The input tree is as shown below
                40
                / \
            20        60
            / \       \
        10        30      80
                          \
                            90
  */
    struct node *root = newNode(40);
    root->left        = newNode(20);
    root->right       = newNode(60);
    root->left->left  = newNode(10);
    root->left->right = newNode(30);
    root->right->right = newNode(80);
    root->right->right->right = newNode(90);
    if (is_bst(root))
        printf("TREE 1 Is BST");
    else
        printf("TREE 1 Not a BST");
    prev = NULL;
/*
    The input tree is as shown below
                50
                / \
            20        30
            / \
        70        80
        / \          \
    10     40     60
*/
    struct node *root1 = newNode(50);
    root1->left  = newNode(20);
    root1->right  = newNode(30);
    root1->left->left  = newNode(70);
    root1->left->right = newNode(80);
    root1->left->left->right = newNode(40);
    root1->left->left->leftt = newNode(90);
    if (is_bst1(root1))
        printf("TREE 2 Is BST");
    else
        printf("TREE 2 Not a BST");
    return 0;
}
~~~

##QUESTION NUMBER: 18
###QUESTION: DESIGN A TREE TO ROTATE LEFT
~~~

#include<stdio.h>
#include<stdlib.h>


struct Node
{
	int key;
	struct Node *left;
	struct Node *right;
	int height;
};


int max(int a, int b);


int height(struct Node *N)
{
	if (N == NULL)
		return 0;
	return 1+max(height(N->left), height(N->right));
}


int max(int a, int b)
{
	return (a > b)? a : b;
}

/* Helper function that allocates a new node with the given key and
	NULL left and right pointers. */
struct Node* newNode(int key)
{
	struct Node* node = (struct Node*)
						malloc(sizeof(struct Node));
	node->key = key;
	node->left = NULL;
	node->right = NULL;
	node->height = 0; // new node is initially added at leaf
	return(node);
}

// A utility function to right rotate subtree rooted with y
// See the diagram given above.
struct Node *rightRotate(struct Node *y)
{
	struct Node *x = y->left;
	struct Node *T2 = x->right;

	// Perform rotation
	x->right = y;
	y->left = T2;

	// Update heights
	y->height = height(y);
	x->height = height(x);

	// Return new root
	return x;
}

// A utility function to left rotate subtree rooted with x
// See the diagram given above.
struct Node *leftRotate(struct Node *x)
{
	struct Node *y = x->right;
	struct Node *T2 = y->left;

	// Perform rotation
	y->left = x;
	x->right = T2;

	// Update heights
	x->height = height(x);
	y->height = height(y);

	// Return new root
	return y;
}

// Get Balance factor of node N
int getBalance(struct Node *N)
{
	if (N == NULL)
		return 0;
	return height(N->left) - height(N->right);
}

// Recursive function to insert a key in the subtree rooted
// with node and returns the new root of the subtree.
struct Node* insert(struct Node* node, int key)
{
	/* 1. Perform the normal BST insertion */
	if (node == NULL)
		return(newNode(key));

	if (key < node->key)
		node->left = insert(node->left, key);
	else if (key > node->key)
		node->right = insert(node->right, key);
	else // Equal keys are not allowed in BST
		return node;

	/* 2. Update height of this ancestor node */
	node->height = height(node);

	/* 3. Get the balance factor of this ancestor
		node to check whether this node became
		unbalanced */
	int balance = getBalance(node);

	// If this node becomes unbalanced, then
	// there are 4 cases

	// Left Left Case
	if (balance > 1 && key < node->left->key)
		return rightRotate(node);

	// Right Right Case
	if (balance < -1 && key > node->right->key)
		return leftRotate(node);

	// Left Right Case
	if (balance > 1 && key > node->left->key)
	{
		node->left = leftRotate(node->left);
		return rightRotate(node);
	}

	// Right Left Case
	if (balance < -1 && key < node->right->key)
	{
		node->right = rightRotate(node->right);
		return leftRotate(node);
	}

	/* return the (unchanged) node pointer */
	return node;
}

// A utility function to print preorder traversal
// of the tree.
// The function also prints height of every node
void preOrder(struct Node *root)
{
	if(root != NULL)
	{
		printf("%d ", root->key);
		preOrder(root->left);
		preOrder(root->right);
	}
}

/* Driver program to test above function*/
int main()
{
struct Node *root = NULL;

/* Constructing tree given in the above figure */
root = insert(root, 10);
root = insert(root, 20);
root = insert(root, 30);
root = insert(root, 40);
root = insert(root, 50);
root = insert(root, 25);

/* The constructed AVL Tree would be
			30
		/ \
		20 40
		/ \	 \
	10 25 50
*/

printf("Preorder traversal of the constructed AVL"
		" tree is \n");
preOrder(root);

return 0;
}

~~~

##QUESTION NUMBER: 19
###QUESTION: DESIGN A TREE TO ROTATE RIGHT
~~~
#include<conio.h>
#include<stdio.h>
#include<stdlib.h>

typedef struct node {
    int data;
    struct node *left, *right;
    int ht;
} node;

node *insert(node *, int);
void preorder(node *);
void inorder(node *);
int height(node *);
node *rotateright(node *);
node *rotateleft(node *);
node *RR(node *);
node *LL(node *);
node *LR(node *);
node *RL(node *);
int BF(node *);

int main() {
    node *root = NULL;
    int x, n, i, op;
    do {
        printf("\n1)Create:");
        printf("\n2)Insert:");
        //printf("\n3)Delete:");
        printf("\n4)Print:");
        printf("\n5)Quit:");
        printf("\n\nEnter Your Choice:");
        scanf("%d", &op);
        switch (op) {
        case 1:
            printf("\nEnter no. of elements:");
            scanf("%d", &n);
            printf("\nEnter tree data:");
            root = NULL;
            for (i = 0; i < n; i++) {
                scanf("%d", &x);
                root = insert(root, x);
            }
            break;
        case 2:
            printf("\nEnter a data:");
            scanf("%d", &x);
            root = insert(root, x);
            break;
        case 3:
            printf("\nEnter a data:");
            scanf("%d", &x);
            root = Delete(root, x);
            break;
        case 4:
            printf("\nPreorder sequence:\n");
            preorder(root);
            printf("\n\nInorder sequence:\n");
            inorder(root);
            printf("\n");
            break;
        }

    } while (op != 5);

    return 0;
}
node * insert(node *T, int x) {
    if (T == NULL) {
        T = (node*) malloc(sizeof(node));
        T->data = x;
        T->left = NULL;
        T->right = NULL;
    } else if (x > T->data)
    {
        T->right = insert(T->right, x);
        if (BF(T) == -2) {
            if (x > T->right->data)
                T = RR(T);
            else
                T = RL(T);
        }
    } else if (x < T->data) {
        T->left = insert(T->left, x);
        if (BF(T) == 2) {
            if (x < T->left->data)
                T = LL(T);
            else
                T = LR(T);
        }
    }
    T->ht = height(T);
    return (T);
}

node * Delete(node *T, int x) {
    node * p;

    if (T == NULL) {
        return NULL;
    } else

    if (x > T->data) // insert in right subtree
    {
        T->right = Delete(T->right, x);
        if (BF(T) == 2) {
            if (BF(T->left) >= 0)
                T = LL(T);
            else
                T = LR(T);
        }
    } else if (x < T->data) {
        T->left = Delete(T->left, x);
        if (BF(T) == -2)//Rebalance during windup
        {
            if (BF(T->right) <= 0)
                T = RR(T);
            else
                T = RL(T);
        }
    } else {
        //data to be deleted is found
        if (T->right != NULL) { //delete its inordersuccesor
            p = T->right;
            while (p->left != NULL)
                p = p->left;

            T->data = p->data;
            T->right = Delete(T->right, p->data);
            if (BF(T) == 2)//Rebalance during windup
            {
                if (BF(T->left) >= 0)
                    T = LL(T);
                else
                    T = LR(T);
            }
        } else
            return (T->left);

    }
    T->ht = height(T);
    return (T);
}

int height(node *T) {
    int lh, rh;
    if (T == NULL)
        return (0);
    if (T->left == NULL)
        lh = 0;
    else
        lh = 1 + T->left->ht;
    if (T->right == NULL)
        rh = 0;
    else
        rh = 1 + T->right->ht;
    if (lh > rh)
        return (lh);
    return (rh);
}
node * rotateright(node *x) {
    node * y;
    y = x->left;
    x->left = y->right;
    y->right = x;
    x->ht = height(x);
    y->ht = height(y);
    printf("rotate right\n");
    return (y);
}
node * rotateleft(node *x) {
    node * y;
    y = x->right;
    x->right = y->left;
    y->left = x;
    x->ht = height(x);
    y->ht = height(y);
    printf("rotate left\n");
    return (y);
}
node * RR(node *T) {
    T = rotateleft(T);
    printf("rotate right right\n");
    return (T);
}
node * LL(node *T) {
    T = rotateright(T);
    printf("rotate left left\n");
    return (T);
}
node * LR(node *T) {
    T->left = rotateleft(T->left);
    T = rotateright(T);
    printf("rotate left right\n");
    return (T);
}
node * RL(node *T) {
    T->right = rotateright(T->right);
    T = rotateleft(T);
    printf("rotate right left\n");
    return (T);
}
int BF(node *T) {
    int lh, rh;
    if (T == NULL)
        return (0);
    if (T->left == NULL)
        lh = 0;
    else
        lh = 1 + T->left->ht;
    if (T->right == NULL)
        rh = 0;
    else
        rh = 1 + T->right->ht;
    return (lh - rh);
}
void preorder(node *T) {
    if (T != NULL) {
        printf("%d(Bf=%d) ", T->data, BF(T));
        preorder(T->left);
        preorder(T->right);
    }
}
void inorder(node *T) {
    if (T != NULL) {
        inorder(T->left);
        printf("%d(Bf=%d) ", T->data, BF(T));
        inorder(T->right);
    }

}
~~~

## QUESTION NUMBER: 20
### QUESTION: DESIGN A TREE TO GET COMMON ANCESTRY
~~~
#include <stdio.h>
#include<stdlib.h>
struct node
{
    int data;
    struct node *left, *right;
};

struct node *lca(struct node *root, int node_1, int node_2)
{
    if (root != NULL)
    {
        if (root->data > node_1 && root->data > node_2)
        {
            return lca(root->left, node_1, node_2);
        }
        if (root->data < node_1 && root->data < node_2)
        {
            return lca(root->right, node_1, node_2);
        }
        return root;
    }
}
struct node *newNode(int data)
{
    struct node* p = (struct node*)malloc(sizeof(struct node));
    p->data = data;
    p->left = p->right = NULL;
    return(p);
}
int main()
{
    struct node *root = newNode(20);
    root->left = newNode(8);
    root->right = newNode(22);
    root->left->left = newNode(4);
    root->left->right = newNode(12);
    root->left->right->left = newNode(10);
    root->left->right->right = newNode(14);

    int node_1 = 10, node_2 = 14;
    struct node *t = lca(root, node_1, node_2);
    printf("LCA of %d and %d is %d \n", node_1, node_2, t->data);
    node_1 = 14, node_2 = 8;
    t = lca(root, node_1, node_2);
    printf("LCA of %d and %d is %d \n", node_1, node_2, t->data);
    node_1 = 10, node_2 = 22;
    t = lca(root, node_1, node_2);
    printf("LCA of %d and %d is %d \n", node_1, node_2, t->data);
    return 0;
}
~~~

##  QUESTION NUMBER: 21
### QUESTION: DESIGN AN AVL
~~~
#include <stdio.h>
#include <stdlib.h>


struct Node {
  int key;
  struct Node *left;
  struct Node *right;
  int height;
};

int max(int a, int b);

int height(struct Node *N) {
  if (N == NULL)
    return 0;
  return N->height;
}

int max(int a, int b) {
  return (a > b) ? a : b;
}

struct Node *newNode(int key) {
  struct Node *node = (struct Node *)
    malloc(sizeof(struct Node));
  node->key = key;
  node->left = NULL;
  node->right = NULL;
  node->height = 1;
  return (node);
}

struct Node *rightRotate(struct Node *y) {
  struct Node *x = y->left;
  struct Node *T2 = x->right;

  x->right = y;
  y->left = T2;

  y->height = max(height(y->left), height(y->right)) + 1;
  x->height = max(height(x->left), height(x->right)) + 1;

  return x;
}

struct Node *leftRotate(struct Node *x) {
  struct Node *y = x->right;
  struct Node *T2 = y->left;

  y->left = x;
  x->right = T2;

  x->height = max(height(x->left), height(x->right)) + 1;
  y->height = max(height(y->left), height(y->right)) + 1;

  return y;
}


int getBalance(struct Node *N) {
  if (N == NULL)
    return 0;
  return height(N->left) - height(N->right);
}

struct Node *insertNode(struct Node *node, int key) {

  if (node == NULL)
    return (newNode(key));

  if (key < node->key)
    node->left = insertNode(node->left, key);
  else if (key > node->key)
    node->right = insertNode(node->right, key);
  else
    return node;



  node->height = 1 + max(height(node->left),
               height(node->right));

  int balance = getBalance(node);
  if (balance > 1 && key < node->left->key)
    return rightRotate(node);

  if (balance < -1 && key > node->right->key)
    return leftRotate(node);

  if (balance > 1 && key > node->left->key) {
    node->left = leftRotate(node->left);
    return rightRotate(node);
  }

  if (balance < -1 && key < node->right->key) {
    node->right = rightRotate(node->right);
    return leftRotate(node);
  }

  return node;
}

struct Node *minValueNode(struct Node *node) {
  struct Node *current = node;

  while (current->left != NULL)
    current = current->left;

  return current;
}


struct Node *deleteNode(struct Node *root, int key) {

  if (root == NULL)
    return root;

  if (key < root->key)
    root->left = deleteNode(root->left, key);

  else if (key > root->key)
    root->right = deleteNode(root->right, key);

  else {
    if ((root->left == NULL) || (root->right == NULL)) {
      struct Node *temp = root->left ? root->left : root->right;

      if (temp == NULL) {
        temp = root;
        root = NULL;
      } else
        *root = *temp;
      free(temp);
    } else {
      struct Node *temp = minValueNode(root->right);

      root->key = temp->key;

      root->right = deleteNode(root->right, temp->key);
    }
  }

  if (root == NULL)
    return root;



  root->height = 1 + max(height(root->left),
               height(root->right));

  int balance = getBalance(root);
  if (balance > 1 && getBalance(root->left) >= 0)
    return rightRotate(root);

  if (balance > 1 && getBalance(root->left) < 0) {
    root->left = leftRotate(root->left);
    return rightRotate(root);
  }

  if (balance < -1 && getBalance(root->right) <= 0)
    return leftRotate(root);

  if (balance < -1 && getBalance(root->right) > 0) {
    root->right = rightRotate(root->right);
    return leftRotate(root);
  }

  return root;
}


void printPreOrder(struct Node *root) {
  if (root != NULL) {
    printf("%d ", root->key);
    printPreOrder(root->left);
    printPreOrder(root->right);
  }
}

int main() {
  struct Node *root = NULL;

  root = insertNode(root, 2);
  root = insertNode(root, 1);
  root = insertNode(root, 7);
  root = insertNode(root, 4);
  root = insertNode(root, 5);
  root = insertNode(root, 3);
  root = insertNode(root, 8);

  printPreOrder(root);

  root = deleteNode(root, 3);

  printf("\nAfter deletion: ");
  printPreOrder(root);

  return 0;
}

~~~

## QUESTION NUMBER: 22
### QUESTION: DESIGN AN AVL WITH ALTERNATE METHOD
~~~
#include<stdio.h>
#include<stdlib.h>
#define MAX 50

struct node
{
        struct node *lchild;
        int info;
        struct node *rchild;
};

struct node *insert(struct node *ptr, int ikey);
int height(struct node *ptr);
int isAVL(struct node *ptr);
struct node *insert(struct node *ptr, int ikey );
int main( )
{
        struct node *root=NULL,*copy_root=NULL, *root1=NULL;
        root = insert(root, 6);
        root = insert(root, 3);
        root = insert(root, 8);
        root = insert(root, 7);
        root = insert(root, 1);
        root = insert(root, 4);
        root = insert(root, 9);
        root = insert(root, 10);
        root = insert(root, 11);
        if( isAVL(root) )
                printf("AVL\n");
        else
                printf("Not AVL\n");
}/*End of main( )*/

int isAVL(struct node *ptr)
{
        int h_l, h_r, diff;
        if(ptr == NULL)
                return 1;
        h_l = height(ptr->lchild);
        h_r = height(ptr->rchild);
        diff = h_l>h_r ? h_l-h_r : h_r-h_l;
        if( diff<=1 &&  isAVL(ptr->lchild) && isAVL(ptr->rchild) )
                return 1;
        return 0;
}

int height(struct node *ptr)
{
        int h_left, h_right;

        if (ptr == NULL) /*Base Case*/
                return 0;

        h_left =  height(ptr->lchild);
        h_right = height(ptr->rchild);

        if (h_left > h_right)
                return 1 + h_left;
        else
                return 1 + h_right;
}/*End of height()*/


struct node *insert(struct node *ptr, int ikey )
{
        if(ptr==NULL)
        {
                ptr = (struct node *) malloc(sizeof(struct node));
                ptr->info = ikey;
                ptr->lchild = NULL;
                ptr->rchild = NULL;
        }
        else if(ikey < ptr->info) /*Insertion in left subtree*/
                ptr->lchild = insert(ptr->lchild, ikey);
        else if(ikey > ptr->info) /*Insertion in right subtree */
                ptr->rchild = insert(ptr->rchild, ikey);
        else
                printf("Duplicate key\n");
        return(ptr);
}/*End of insert( )*/

~~~

## QUESTION NUMBER: 23
### QUESTION: DESIGN A TREE TO FIND SUM OF NODES
~~~
#include <stdio.h>
#include <stdlib.h>

struct btnode
{
    int value;
    struct btnode *l;
    struct btnode *r;
}*root = NULL, *ptr, *temp;


int find_depth(struct btnode *);
int modify_tree(struct btnode *);
void printout(struct btnode *);
struct btnode* newnode(int);

void main()
{
    int d;

    root  =  newnode(50);
    root->l  =  newnode(20);
    root->r  =  newnode(30);
    root->l->l  =  newnode(70);
    root->l->r  =  newnode(80);
    root->l->r->r  =  newnode(60);
    root->l->l->l  =  newnode(10);
    root->l->l->r  =  newnode(40);
    printout(root);
    ptr = root;
    d = find_depth(ptr);
    printf("Depth of tree is %d\n",d);
    printf("tree elements after modification are ----\n");
    modify_tree(ptr);
    printout(ptr);
}


struct btnode* newnode(int value)
{
    struct btnode* node  =  (struct btnode*)malloc(sizeof(struct btnode));
    node->value  =  value;
    node->l  =  NULL;
    node->r  =  NULL;
    return(node);
}


int find_depth(struct btnode* tree)
{
    int ldepth, rdepth;

    if (tree == NULL)
        return 0;
    else
    {
        ldepth = find_depth(tree->l);
        rdepth = find_depth(tree->r);
        if (ldepth > rdepth)
            return ldepth + 1;
        else
            return rdepth + 1;
    }
}


int modify_tree(struct btnode *tree)
{
    int i, original;

    if (tree == NULL)
        return 0;
    original = tree->value;
    tree->value = modify_tree(tree->l) + modify_tree(tree->r);
    return tree->value + original;
}


void printout(struct btnode *tree)
{
    if (tree->l)
        printout(tree->l);
    printf("%d\n", tree->value);
    if (tree->r)
        printout(tree->r);
}

~~~

## QUESTION NUMBER: 24
### QUESTION: DESIGN A TREE TO COUNT LEAF NODE
~~~

#include <stdio.h>
#include <stdlib.h>


struct node
{
	int data;
	struct node* left;
	struct node* right;
};


unsigned int getLeafCount(struct node* node)
{
if(node == NULL)
	return 0;
if(node->left == NULL && node->right==NULL)
	return 1;
else
	return getLeafCount(node->left)+
		getLeafCount(node->right);
}


struct node* newNode(int data)
{
struct node* node = (struct node*)
					malloc(sizeof(struct node));
node->data = data;
node->left = NULL;
node->right = NULL;

return(node);
}

int main()
{

struct node *root = newNode(1);
root->left	 = newNode(2);
root->right	 = newNode(3);
root->left->left = newNode(4);
root->left->right = newNode(5);

printf("Leaf count of the tree is %d", getLeafCount(root));

getchar();
return 0;
}
~~~