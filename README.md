
#include <stdio.h>

int main() {
printf("25331A05E9\n");
    int n,i=1,fact=1;
    printf("enter the number");
    scanf("%d",&n);
    while(i<=n){
        fact=fact*i;
        i++;
    }
printf("%d",fact);
    return 0;
}
