# QUESTIONS OF ASSIGNMENT NUMBER 1

## QUESTION NUMBER: 01
### QUESTION: Read an array of numbers with size n and count frequency of positive/negative numbers
~~~
#include <stdio.h>
int countPositiveNumbers(int* arr, int n)
{
	int pos_count = 0;
	int i;
	for (i = 0; i < n; i++) {
		if (arr[i] > 0)
			pos_count++;
	}
	return pos_count;
}
int countNegativeNumbers(int* arr, int n)
{
	int neg_count = 0;
	int i;
	for (i = 0; i < n; i++) {
		if (arr[i] < 0)
			neg_count++;
	}
	return neg_count;
}
void printArray(int* arr, int n)
{
	int i;

	printf("Array: ");
	for (i = 0; i < n; i++) {
		printf("%d ", arr[i]);
	}
	printf("\n");
}
int main()
{
	int arr[] = { 2, -1, 5, 6, 0, -3 };
	int n;
	n = sizeof(arr) / sizeof(arr[0]);

	printArray(arr, n);

	printf("Count of Positive elements = %d\n",
		countPositiveNumbers(arr, n));
	printf("Count of Negative elements = %d\n",
		countNegativeNumbers(arr, n));

	return 0;
}
![assi1](https://user-images.githubusercontent.com/83582194/170561288-9dbf38fa-4fb4-42f1-8274-f6c47d5ad260.png)

~~~

## QUESTION NUMBER: 02
### QUESTION: Read an array of n numbers. Input the number from keyboard (consider it as a key number) and check whether the key number is present in the array or not, also display the index at which the key number is present
~~~
#include<stdio.h>
void index(int a[10], int n, int key);
void read_array(int a[10], int n);

void main()
{
    int a[10], n, key;
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_array(a,n);
    printf("Enter the element to be searched : ");
    scanf("%d", &key);
    index(a,n,key);
}
void read_array(int a[10], int n)
{
    printf("Enter %d numbers : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void index(int a[10], int n, int key)
{
    int flag = 0, i = 0;
    for(i=0; i<n; i++)
    {
        if(a[i]==key)
        {
            flag = 1;
            break;
        }
    }
    if(flag)
        printf("%d is present in the array and it's index = %d", key, i);
    else
        printf("%d was not found.", key);
}

![assi2](https://user-images.githubusercontent.com/83582194/170561388-3b50a2cd-f914-45c2-a41c-82e79f1e950c.png)

~~~
## QUESTION NUMBER: 03
### QUESTION: There is a company NI Infotech which has N number of employees working in it. NI Infotech gives bonus to its employees according to the following terms and conditions.
![IMP](https://user-images.githubusercontent.com/83582194/170561614-7b5041b3-bbd8-44c8-892f-fba572e8878c.PNG)
calculate the bonus for N employees and display the salary of N employees after getting bonus.
~~~
#include<stdio.h>
#include<stdlib.h>
main()
{
int experience;
float BS,total_bonus;
printf("enter the Basic salary and experience of an employee\n");
scanf("%f%d",&BS,&experience);
if(experience<=0||BS<=0)
{
printf("invalid input entered by the user\n");
exit(0);
}
else if(experience>=5&&experience<=7)
total_bonus=(0.1)*BS;
else if(experience>=8&&experience<=10)
total_bonus=(0.2)*BS;
else
total_bonus=(0.3)*BS;
printf("total_bonus of an employee=%f\n",total_bonus);
}
![assi3](https://user-images.githubusercontent.com/83582194/170561719-292fd02a-1e10-4a3c-b6c6-ee5c836917b7.png)

~~~
## QUESTION NUMBER: 04
### QUESTION: In a class there are 10 students. Course teacher of “DS with Applications ” wants to calculate the class average and also count total number of students who scored above and below class average. Most of the students IQ is very high. Help course teacher to solve the above problem. 
~~~
#include<stdio.h>
typedef struct student
{
    int id, marks;
}s;

void read(s a[10], int n)
{
    printf("Enter student id and marks : \n");
    for(int i=0; i<n; i++)
        scanf("%d %d", &a[i].id, &a[i].marks);
}

void compute(s a[10], int n)
{
    int above_avg = 0, below_avg = 0, sum = 0;
    float avg;
    for(int i=0; i<n; i++)
        sum = sum + a[i].marks;
    avg = (float)sum/n;
    for(int i=0; i<n; i++)
    {
        if(a[i].marks<avg)
            below_avg++;
        else
            above_avg++;
    }
    printf("Class Average = %f\nNo. of students above class avg = %d\nNo. of students below class avg = %d",avg,above_avg,below_avg);
}

void main()
{
    s a[10];
    int n;
    printf("Enter the number of students : ");
    scanf("%d", &n);
    read(a,n);
    compute(a,n);
}
![assi4](https://user-images.githubusercontent.com/83582194/170561852-e25ee70e-3d45-4ca6-90c5-c4f56c339be3.png)

~~~
## QUESTION NUMBER: 05
### QUESTION: KLE Technological University is a well know university for its academic excellence and Innovations. It provides a well structured LIBRARY facility for its students. Students can avail book facility of the LIBRARY. A student can take a book for a period of maximum of 15 days.  If returned after the deadline, a student has to pay penalty of Rs 2.0/day.

In the month of January 2021, there are N students who returned the book late. For each student, read the number of days after the deadline, he/she is returning the book. calculate the followings.
i)	Calculate the average penalty collected.
ii)	Calculate the Maximum penalty paid by a student.
iii)	Calculate the minimum penalty paid by a student.
iv)	Calculate the total penalty collected.

~~~
#include<stdio.h>
typedef struct student
{
    int id, no_days, penalty;
}s;
void read(s a[50], int n);
void compute(s a[50], int n);
void main()
{
    int n;
    s a[50];
    printf("Enter the number of students : ");
    scanf("%d", &n);
    read(a,n);
    compute(a,n);
}
void read(s a[50], int n)
{
    printf("Enter student's id and no. of days after the deadline :\n");
    for(int i=0; i<n; i++)
        scanf("%d %d", &a[i].id, &a[i].no_days);
}

void compute(s a[50], int n)
{
    int i=0, total_p = 0, max_p, min_p;
    float avg_penalty;
    for(i=0; i<n; i++)
    {
        a[i].penalty = 2*a[i].no_days;
        total_p = total_p + a[i].penalty;
    }
    avg_penalty = (float)total_p/n;
    max_p = a[0].penalty;
    min_p = a[0].penalty;
    for(i=1; i<n; i++)
    {
        if(a[i].penalty>max_p)
            max_p = a[i].penalty;
        if(a[i].penalty<min_p)
            min_p = a[i].penalty;
    }
    printf("Average Penalty = %f\n", avg_penalty);
    printf("Max Penalty = %d\nMin Penalty = %d\n", max_p, min_p);
    printf("Total Penalty = %d\n", total_p);
}

![assi5](https://user-images.githubusercontent.com/83582194/170561959-68cb7d7c-7a38-47f9-b7eb-448dfb1410f0.png)

~~~
## QUESTION NUMBER: 06
### QUESTION: KLE Technological University is a well know university for its academic excellence and Innovations. Top ranked students, always prefer the University for their Graduation in BE. Assume that for the year 2020-21 there are N students admitted to the university for the 1st year. Help University to do the followings.
i)	Read the rankings of N students.
ii)	Arrange the rankings in ascending order.
iii)	Display the highest and lowest ranks of students.

~~~
#include<stdio.h>
void read(int a[50], int n);
void compute_rank(int a[50], int n);
void print(int a[50], int n);
void main()
{
    int n, a[50];
    printf("Enter the no. of students : ");
    scanf("%d", &n);
    read(a,n);
    compute_rank(a,n);
    print(a,n);
}
void read(int a[50], int n)
{
    printf("Enter the ranks of %d students : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}
void compute_rank(int a[50], int n)
{
    int temp;
    for(int i=0; i<n; i++)
    {
        for(int j=i+1; j<n; j++)
            if(a[i]>a[j])
            {
                temp = a[i];
                a[i] = a[j];
                a[j] = temp;
            }
    }
}
void print(int a[50], int n)
{
    printf("Ranks in ascending order : ");
    for(int i=0; i<n; i++)
        printf("%d ", a[i]);
    printf("\nLowest Rank = %d\nHighest Rank = %d\n", a[0], a[n-1]);
}

![assi6](https://user-images.githubusercontent.com/83582194/170562061-59abf1be-dc3d-46ae-ac7d-2570e33295ba.png)

~~~
## QUESTION NUMBER: 07
### QUESTION: 7)	Income tax department will collect the tax from the tax payers all around the Nation. For the financial year 2019-20, assume that the Income tax department has collected the tax from N number of tax payers. Help the Income tax department to do the followings.
 
i)	Calculate the total number of tax payers who paid tax more than 2.5lakhs.
ii)	Calculate the total number of tax payers who paid tax between 50000 rupees to 150000rupees.
iii)	Calculated the average tax collected.


~~~
#include<stdio.h>
void read(int a[50], int n);
void calculation(int a[50], int n);
void main()
{
    int n, a[50];
    printf("Enter the no. tax payers : ");
    scanf("%d", &n);
    read(a,n);
    calculation(a,n);
}
void read(int a[50], int n)
{
    printf("Enter the tax paid by : \n");
    for(int i=0; i<n; i++)
    {
        printf("Tax payer %d : ", i+1);
        scanf("%d", &a[i]);
    }
}

void calculation(int a[50], int n)
{
    int c1 = 0, c2 = 0, sum = 0;
    float avg;
    for(int i=0; i<n; i++)
    {
        if(a[i]>250000)
            c1++;
        if(a[i]>50000 && a[i]<150000)
            c2++;
        sum = sum + a[i];
    }
    avg = sum/n;
    printf("Total number of tax payers who paid tax more than 2.5 lakhs : %d\n", c1);
    printf("Total number of tax payers who paid tax between 50000 rupees to 150000 rupees : %d\n", c2);
    printf("Average tax collected = %f", avg);
}

![assi7](https://user-images.githubusercontent.com/83582194/170562138-6309e0c4-b87d-438e-8371-32ac4e3569bf.png)

~~~
## QUESTION NUMBER: 08
### QUESTION: A middle class family would always like to spend the money wisely, because of their financial status. They can’t afford to purchase the luxurious items unlike the Rich Class family. Even if they do, they do it very occasionally.  In order to keep track of the expenditure of the entire year, the middle class family maintains a record of how much they spent every month of that year.
Assume that for the year 2020, the family maintains a record of expenditure for each month. At the end of the year, the family would like to know followings about their expenditure. 
i)	Which month of the year they spent more (display month number)
ii)	Which month of the year they spent less(display month number)
iii)	Which are the months they spent more than 35000 rupees?(display month number)
iv)	Calculate the average expenditure of the family for the year.

~~~
#include<stdio.h>
typedef struct expenditure
{
    int month_no, exp;
}e;
void read(e a[12]);
void compute(e a[12]);
void main()
{
    e a[12];
    read(a);
    compute(a);
}
void read(e a[12])
{
    printf("Enter month no. and corresponding expenditure : \n");
    for(int i=0; i<12; i++)
        scanf("%d %d", &a[i].month_no, &a[i].exp);
}
void compute(e a[12])
{
    float avg;
    int total_exp, max_exp, min_exp, max = 0, min = 0;
    max_exp = a[0].exp;
    min_exp = a[0].exp;
    total_exp = a[0].exp;
    printf("The months they spent more than 35000 rupees : ");
    if(a[0].exp>35000)
        printf("%d ", a[0].month_no);
    for(int i=1; i<12; i++)
    {
        total_exp += a[i].exp;
        if(a[i].exp>max_exp)
        {
            max_exp = a[i].exp;
            max = i;
        }
        if(a[i].exp<min_exp)
        {
            min_exp = a[i].exp;
            min = i;
        }
        if(a[i].exp>35000)
            printf("%d ", a[i].month_no);
    }
    avg = (float)total_exp/12;
    printf("\nMonth of the year they spent more : %d\n", a[max].month_no);
    printf("Month of the year they spent less : %d\n", a[min].month_no);
    printf("Average Expenditure = %f", avg);
}

![assi8](https://user-images.githubusercontent.com/83582194/170562437-14da5726-87a1-4a3a-bb27-6951d4615bcc.png)

~~~
## QUESTION NUMBER: 09
### QUESTION: C programming for problem solving is a course offered to first semester students of KLE Technological University. The course conducts POST TESTs to students for a maximum of 10 marks. Once all the POST TESTS are conducted, the marks scored by each student will be announced. Help the course teacher to do the followings.
i)	How many students scored EVEN marks?
ii)	How many students scored ODD marks?
iii)	Find, if any student scored 100% marks? Display appropriate message.
iv)	How many students scored 100% marks?

~~~
#include<stdio.h>
void read_data(int a[50], int n);
void compute(int a[50], int n);
void main()
{
    int n, a[50];
    printf("Enter the number of students : " );
    scanf("%d", &n);
    read_data(a,n);
    compute(a,n);
}
void read_data(int a[50], int n)
{
    printf("Enter the marks of %d students : ");
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void compute(int a[50], int n)
{
    int even = 0, odd = 0, max_count = 0;
    for(int i=0; i<n; i++)
    {
        if(a[i]%2 == 0)
            even++;
        else
            odd++;
        if(a[i]==100)
            max_count++;
    }
    printf("No. of students with even marks - %d\n", even);
    printf("No. of students with odd marks - %d\n", odd);
    if(max_count>0)
        printf("Students have scored 100% marks.\nNo. of students who scored 100% marks - %d\n", max_count);
    else
        printf("No student has scored 100% marks.");
}
![assi9](https://user-images.githubusercontent.com/83582194/170562526-7b7af17f-ceec-4b8d-bc98-e59a566d9e8c.png)

~~~
## QUESTION NUMBER: 10
### QUESTION: Ashish is studying in 3RD standard in KENDRIYA VIDYALA, Hubballi.  He is writing the Mathematics Test in the school. 
One of the questions was to find the PRIME NUMBERS among a set of N numbers. Help Ashish to find the PRIME numbers.

~~~
#include<stdio.h>
void read_no(int a[50], int n);
void prime_no(int n);

void main()
{
    int n, a[50];
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_no(a,n);
    printf("Prime numbers in the array are : \n");
    for(int i=0; i<n; i++)
        prime_no(a[i]);
}
void read_no(int a[50], int n)
{
    printf("Enter %d numbers : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void prime_no(int n)
{
    int flag = 1;
    if(n==0 || n==1)
        flag = 0;
   else
    {
        for(int i=2; i<(n/2); i++)
        {
            if(n%i==0)
            {
                flag = 0;
                break;
            }
        }
    }
    if(flag==1)
        printf("%d\n",n);
}

![assi10](https://user-images.githubusercontent.com/83582194/170562618-08ba1fb7-8942-49bb-91d9-96effa4c6ecc.png)

~~~
## QUESTION NUMBER: 11
### QUESTION: Godrej constructed a new Apartment with N flats, in Hubballi. At the end of each month the Secretary of the apartment, collects the total units of electricity consumed by each flat.  As per the table given below, help Secretary to calculate the total bill to be paid by each flat.
Units Consumed | Charges apply
-- | --
0-100 | 1.5 Rs/Unit
101-250 | 2.3 Rs/Unit, for above 100 units
251-600 | 4.0 Rs/Unit, for above 250 units
Above 600 | 5.5 Rs/Unit, for above 600 units

~~~
#include<stdio.h>
typedef struct flats
{
    int units;
    float amt;
}f;
void read_data(f a[20], int n);
void compute(f a[20], int n);
void main()
{
    int n;
    f a[20];
    printf("Enter the no. of flats : ");
    scanf("%d", &n);
    read_data(a,n);
    compute(a,n);
}
void read_data(f a[20], int n)
{
    printf("Enter units consumed by : \n");
    for(int i=0; i<n; i++)
    {
        printf("Flat %d : ", i+1);
        scanf("%d", &a[i].units);
    }
}

void compute(f a[20], int n)
{
    printf("\nTotal bill to be paid by each flat : \n");
    for(int i=0; i<n; i++)
    {
        if(a[i].units<=100)
            a[i].amt = 1.5*a[i].units;
        else if(a[i].units<=250)
                a[i].amt = 1.5*100 + 2.3*(a[i].units-100);
             else if(a[i].units<=600)
                     a[i].amt = 1.5*100 + 2.3*150 + 4.0*(a[i].units-250);
                  else if(a[i].units>600)
                          a[i].amt = 1.5*100 + 2.3*150 + 4.0*350 + 5.5*(a[i].units-600);
        printf("Flat no.%d = %f\n", i+1, a[i].amt);
    }
}

![assi11](https://user-images.githubusercontent.com/83582194/170563328-b6d31d25-9237-4ecd-a77d-2a80aa6b4645.png)

~~~
## QUESTION NUMBER: 12
### QUESTION: Write a modular c program to perform the following:
 a) Read 1D array
 b) Display 1D array
 c) To find the maximum digit in every element of an array and find sum of all maximum digits.
Write a suitable main function to call the above user defined functions
        Example: 
	Input: arr[3] = {132,458,732}
	Output: Maximum digit in a[0]=3
	Maximum digit in a[1]=8
	Maximum digit in a[2]=7
	Sum=3+8+7=18

~~~
#include<stdio.h>

void read_array(int a[20], int n)
{
    printf("Enter %d numbers : ", n);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void display_array(int a[20], int n)
{
    printf("Array elements are : ");
    for(int i=0; i<n; i++)
        printf("%d ", a[i]);
    printf("\n");
}

void max_digit(int a[20], int n)
{
    int b[10], j, k, max, sum = 0;
    for(int i=0; i<n; i++)
    {
        j = 0;
        while(a[i]!=0)
        {
            b[j] = a[i]%10;
            a[i] = a[i]/10;
            j++;
        }
        max = b[0];
        for(k=0; k<j; k++)
        {
            if(b[k]>max)
                max = b[k];
        }
        printf("Maximum digit in a[%d] = %d\n", i, max);
        sum += max;
    }
    printf("Sum = %d", sum);
}

void main()
{
    int n, a[20];
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_array(a,n);
    display_array(a,n);
    max_digit(a,n);
}

![assi12](https://user-images.githubusercontent.com/83582194/170563477-ca859df0-3caf-4dd5-808a-09051cc4ffd8.png)

~~~
## QUESTION NUMBER: 13
### QUESTION: Write a modular C program to read a list of n random numbers and check whether each element of an array is perfect number or not.
~~~
#include <stdio.h>

int main()
{
    int i, num, sum = 0;

    printf("Enter any number to check perfect number: ");
    scanf("%d", &num);
    for(i = 1; i <= num / 2; i++)
    {
        if(num%i == 0)
        {
            sum = sum+i;
        }
    }

    if(sum == num && num > 0)
    {
        printf("%d is PERFECT NUMBER", num);
    }
    else
    {
        printf("%d is NOT PERFECT NUMBER", num);
    }

    return 0;
}
![assi13](https://user-images.githubusercontent.com/83582194/170563554-c84e0b11-ed5b-450f-8fa4-9f662208cb13.png)

~~~
## QUESTION NUMBER: 14
### QUESTION: Find equilibrium index in an array. An index is equilibrium, where sum of right side elements is equal to sum of left side elements.
Ex: A={-7,1,5,2,-4,3,0} Here '3' is equilibrium index since A[0]+A[1]+A[2] = A[4]+A[5]+A[6].

~~~
#include<stdio.h>
int main()
{
int n;
printf("\nEnter the number of elements : ");
scanf("%d",&n);
int arr[n];
printf("\nInput the array elements : ");
for(int i = 0; i < n; i++)
{
scanf("%d",&arr[i]);
}
printf("\nEquilibrium Index : %d\n", equilibrium_index(arr, n));
return 0;
}

int equilibrium_index(int arr[], int n)
{
int i, j;
int leftsum, rightsum;

for (i = 0; i < n; ++i) {

leftsum = 0;
for (j = 0; j < i; j++)
leftsum += arr[j];

rightsum = 0;
for (j = i + 1; j < n; j++)
rightsum += arr[j];

if (leftsum == rightsum)
return i;
}

return -1;
}


![assi14](https://user-images.githubusercontent.com/83582194/170563638-467e941d-8789-444e-a682-473ccffd9854.png)

~~~
## QUESTION NUMBER: 15
### QUESTION: Calculate the minimum number of platforms required for a railway station so that no train waits. Given arrival and departure of all trains (in 24Hr format) in separate arrays.
 	  Ex: arr[] = {9.00, 9.40, 9.50, 11.00, 15.00, 18.00}
		dep[] = {9:10, 12.00, 11.20, 11.30, 19.00, 20.00}


~~~

#include<stdio.h>

void read_array(int a[20], int n, char s[10])
{
    printf("Enter %d %s time : ", n, s);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void min_platform(int a[20], int d[20], int n)
{
    int min_p, max = 1;
    for(int i=0; i<n; i++)
    {
        min_p = 1;
        for(int j=i+1; j<n; j++)
        {
            if((a[i]>=a[j] && a[i]<=d[j]) || (a[j]>=a[i] && a[j]<=d[i]))
                min_p++;
        }
        if(min_p>max)
            max = min_p;
    }
    printf("Minimum no. of platforms required = %d", max);
}

void main()
{
    int a[20], d[20], n;
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_array(a,n, "arrival");
    read_array(d,n, "departure");
    min_platform(a,d,n);
}
![assi15](https://user-images.githubusercontent.com/83582194/170563721-dbeb9194-ea15-4abd-956d-638291f3943a.png)

~~~
## QUESTION NUMBER: 16
### QUESTION: Write a modular C program to reverse an array.
~~~
#include<stdio.h>
#include<stdlib.h>
void out(char a[50]);
void main()
{
    char a[50];
    printf("Enter a string\n");
    scanf("%s",a);
    out(&a);
}
void out(char a[50])
{
    int i=0,c=0,x=0;
    char b[50];
    while(a[i]!=0)
    {
        i++;
    }
    c=i;
    for(i=0;i<c;i++)
    {
        b[c-x-1]=a[i];
        x++;
    }
    printf("%s",b);
}

~~~
## QUESTION NUMBER: 17
### QUESTION: Read the 2 sets(2 arrays) of numbers with same size n. Then exchange the content of two sets.


~~~
#include<stdio.h>

void read_array(int a[10], int n, char s)
{
    printf("Enter %d numbers of array %c : ", n, s);
    for(int i=0; i<n; i++)
        scanf("%d", &a[i]);
}

void exchange_array(int a[20], int b[20], int n)
{
    int temp;
    for(int i=0; i<n; i++)
    {
        temp = a[i];
        a[i] = b[i];
        b[i] = temp;
    }
}

void print_array(int a[20], int n)
{
    for(int i=0; i<n; i++)
        printf("%d ", a[i]);
}

void main()
{
    int n, a[20], b[20];
    printf("Enter the value of n : ");
    scanf("%d", &n);
    read_array(a,n,'A');
    read_array(b,n,'B');
    exchange_array(a,b,n);
    printf("Array elements of A : ");
    print_array(a,n);
    printf("\nArray elements of B : ");
    print_array(b,n);
}
![assi17](https://user-images.githubusercontent.com/83582194/170563982-cd95a344-e326-4613-b8be-55fd9c37098d.png)

~~~
## QUESTION NUMBER: 18
### QUESTION: Read an array of numbers with size n and another number m. then for every element print the sum of m next numbers in sequence from array.
~~~

#include <stdio.h>
int sum(int arr[], int n);
int main()
{
	int arr[] = {12, 3, 4, 15};
	int n = sizeof(arr[0]);
	printf("Sum of given array is %d", sum(arr, n));
	return 0;
}
int sum(int arr[], int n)
{
	int sum = 0;
	for (int i = 0; i < n; i++)
	sum =sum+ arr[i];

	return sum;
}


![assi18](https://user-images.githubusercontent.com/83582194/170564061-3e3d08f0-b923-45bb-88c6-06dd3d6b08e4.png)

~~~
## QUESTION NUMBER: 19
### QUESTION: Read n number and sort  them using bubble sort
~~~
#include<stdio.h>
#include<stdlib.h>
void read(int a[10],int n);
void print(int a[10],int n);
void bubble(int a[10],int n);
int main()
{
    int n,a[10];
    printf("Enter number of elements");
    scanf("%d",&n);
    printf("Enter %d numbers:\n",n);
    read(a,n);
    printf("before sorted\n");
    print(a,n);
    printf("\nsorted array:\n");
    bubble(a,n);
    return 0;
}
void read(int a[10],int n)
{
   int i;
   for(i=0;i<n;i++)
   {
       scanf("%d",&a[i]);
   }
}
void print(int a[10],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("%d\t",a[i]);
    }
}
void bubble(int a[10],int n)
{
   int i,j,swap;
   for(i=0;i<n-1;i++)
   {
       for(j=0;j<n-i-1;j++)
       {
           if(a[j]>a[j+1])
           {
               swap=a[j];
               a[j]=a[j+1];
               a[j+1]=swap;
           }
       }
   }
   print(a,n);
}
![assi19](https://user-images.githubusercontent.com/83582194/170564143-0c655dc3-a55c-4797-8f91-05d2cd9ad80f.png)

~~~