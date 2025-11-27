//# terexcode.
//A simple user defined c language code for removing duplicate characters of a string array.
#include<stdio.h>
#include <string.h>
void duplicate(char str[100])
{ int n = strlen(str);
int i,j,k;  //i for checking character of every string.
           // j for checking wheather the character has been used or not.
           //k for relacing the character which has been used by the next coming character.

for(i =0; i<n;i++)
{ for(j=i+1; j<n;j++)
{if (str[i]==str[j])
 {for(k=j; k<n;k++)
  str[k]=str[k+1];}
  }}}
  int main()
  { char str[100];
    printf("Enter String: ");
    fgets(str,sizeof(str),stdin);
    duplicate(str);
    printf("\nSorted string: ");
    printf("%s",str);
    return 0;
    }
