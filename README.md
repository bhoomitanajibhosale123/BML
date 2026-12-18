# BML
#include &lt;stdio.h> int main()   {     int a[2][3], i, j;     for(i = 0; i &lt; 2; i++)       {          for(j = 0; j &lt; 3; j++)          {               printf("Enter number for position [%d][%d]: ", i, j);             scanf("%d", &amp;a[i][j]);          }      }      printf("The matrix is:\n");     for(i = 0; i &lt; 2; i++)       {     
