# C-Program-for-factorial-for-20-digits-
#include<stdio.h>
//Function Definition
unsigned long long factorial(int n)
{
    int i;
    unsigned long long fact = 1;
    for (i = 1; i <= n; i++)
        {
            fact = fact * i;
        }
    return fact;
}
int main()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);

    printf("factorial = %llu", factorial(num)); //Function Call
    return 0;
}
/* output
Enter a number: 20
factorial = 2432902008176640000
