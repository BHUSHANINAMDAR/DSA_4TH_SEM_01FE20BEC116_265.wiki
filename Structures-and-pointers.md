# STRUCTURES AND POINTERS
## 1]ADDITION OF POINTERS
~~~
#include<stdio.h>

void add(int *a, int *b);

void main()
{
    int a, b, sum;
    int *aptr, *bptr;
    aptr = &a;
    bptr = &b;
    printf("Enter two values : ");
    scanf("%d %d", aptr, bptr);
    sum = *aptr + *bptr;
    add(aptr, bptr);
}

void add(int *a, int *b)
{
    int sum;
    sum = *a + *b;
    printf("Sum = %d", sum);
}
~~~

## 2] Pointers to Pointers - 2D Array
~~~
#include<stdio.h>

void read_2d_array(int a[10][10], int m, int n)
{
    printf("Enter 2D array : \n");
    for(int i=0; i<m; i++)
        for(int j=0; j<n; j++)
            scanf("%d", &a[i][j]);
}

void display_2d_array(int a[10][10], int m, int n)
{
    printf("2D Array Elements are : \n");
    for(int i=0; i<m; i++)
    {
        for(int j=0; j<n; j++)
            printf("%d ", *(*(a+i)+j));
        printf("\n");
    }
}

void main()
{
    int a[10][10], m, n;
    printf("Enter the no. of rows and columns : ");
    scanf("%d %d", &m, &n);
    read_2d_array(a,m,n);
    display_2d_array(a,m,n);
}
~~~

## 3] Pointer Structure
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct stduent
{
    int id;
    char name[20];
}s;

void read_data(s *a, int n)
{
    printf("Enter student's name and id : \n");
    for(int i=0; i<n; i++)
        scanf("%s %d", (a+i)->name, &(a+i)->id);
}

void display_data(s *a, int n)
{
    printf("Student details : \n");
    for(int i=0; i<n; i++)
        printf("%d - %s\n", (a+i)->id, (a+i)->name);
}

void main()
{
    int n;
    printf("Enter the no. of students : ");
    scanf("%d", &n);
    s *a = (s*)malloc(n*sizeof(s));
    if(a==NULL)
    {
        exit(0);
    }
    read_data(a,n);
    display_data(a,n);
}
~~~
## 4] Largest of the array using pointers.
~~~
#include<stdio.h>

void read_array(int a[10], int n)
{
    printf("Enter %d values: ", n);
    for(int i=0; i<n; i++)
        scanf("%d", (a+i));
}

void largest(int a[10], int n)
{
    int *l;
    l = a;
    for(int i=0; i<n; i++)
    {
        if((*l)<(*(a+i)))
            l = a+i;
    }
    printf("Largest = %d", *l);
}

void main()
{
    int n, a[10];
    printf("Enter the value  of n = ");
    scanf("%d", &n);
    read_array(a,n);
    largest(a,n);
}
~~~

## 5] Array of structures
~~~
#include<stdio.h>

typedef struct student
{
    int id;
    char name[20];
}s;

void read_data(s a[50], int n)
{
    printf("Enter student's name and id : \n");
    for(int i=0; i<n; i++)
        scanf("%s %d", a[i].name, &a[i].id);
}

void display_data(s a[50], int n)
{
    printf("Student details : \n");
    for(int i=0; i<n; i++)
        printf("%d - %s\n", a[i].id, a[i].name);
}

void main()
{
    int n;
    s a[50];
    printf("Enter the no. of students : ");
    scanf("%d", &n);
    read_data(a,n);
    display_data(a,n);
}
~~~
## 5] Structure - Dynamic Memory Allocation
~~~
#include<stdio.h>
#include<stdlib.h>

typedef struct student
{
    int id;
    char name[20];
}s;

void read_data(s *ptr, int n)
{
    printf("Enter name & id : \n");
    for(int i=0; i<n; i++)
        scanf("%s %d", (ptr+i)->name, (ptr+i)->id);
}

void display_data(s *ptr, int n)
{
    printf("Student details : \n");
    for(int i=0; i<n; i++)
        printf("%d - %s\n", (ptr+i)->id, (ptr+i)->name);
}

void main()
{
    int n;
    printf("Enter the no. of students : ");
    scanf("%d",&n);
    s *ptr = (s*)malloc(5*sizeof(s));
    if(ptr==NULL)
       exit(0);
    read_data(ptr, n);
    display_data(ptr, n);
}
~~~