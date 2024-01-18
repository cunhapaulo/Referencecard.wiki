## Description

This is an absolutly naïve C++ program that plots trigonometric funtions
graphics in text mode.

You may compile it with gcc 10.x and the following command line:
```bash 
$ g++ prog.cc -Wall -Wextra -O2 -march=native -I/opt/wandbox/boost-1.75.0-gcc-10.5.0/include -std=gnu++2a -pedantic
```

Available to be run at [Wandbox](https://wandbox.org/permlink/76WF1MINbPRhNU7v).

```C++
/*
 ****************************************
 *
 *  SMALL TEXT PLOTING FUNCTION
 *
 *      Copyright (c) 2023 Paulo Cunha
 *      (cunha.paulo@gmail.com)
 *
 *
 ****************************************
*/

#include <stdio.h>
#include <math.h>

void    plot(int, double, char);
double  rect_sin(double);
double  norm_sin(double);

int main()
{
    double  i;
    double  factor=50;
    double  _PI   =3.1315926;
    int     scale = 140;
    

    for(i=0.0; i < _PI; i+=0.0125)
        {
            // Plot of sine wave
            // plot(scale, factor*sin(4*i), '.');

            // Plot of conjunction of two sine waves
             plot(scale, factor*(sin(2*i)+sin(12*i))/2, '*');

            // Plot of a rectified sine wave
            // plot(scale, factor*rect_sin(2*i), '.' );

            // Plot of a simple normal sine wave
            // plot(scale, factor*norm_sin(2*i), '.' );
            
            // plot(scale, factor*norm_sin(3*i), 'x' );

            // Two simultaneous plots
            // ((int) (10000.0 * i) % 2 == 0) ? plot(scale, factor*sin(2*i), '.') : plot(scale, factor*cos(4*i), '*');
            
        }
    
    return(0);    
}


void plot(int scale, double v, char symbol)
{
    int center = scale/2;
    int val= (int) v % scale;
        
    if (val >= 0)
    {
        for(int i=0; i < center; i++) {printf(" ");} 
        printf("|");
        
        for(int i=0; i < val; i++) {printf(">");}
        printf("%c (%3.3f)\n", symbol, v);
    }
    else
    {
        for(int i=0; i < center+val; i++) {printf(" ");}
        //printf("(%.2f) %c", v, symbol);      
        printf("%c",symbol);      

        for(int i=0; i < -val-1 ; i++) {printf("<");}
        printf("|\n");  
    }
}

double rect_sin(double i)
{
    return(fabs(sin(4*i)));
}

double norm_sin(double i)
{
    return(sin(4*i));
}
```