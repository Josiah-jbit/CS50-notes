                 ***Language C++***

<i>#include <stdio.h></i>

<i>int main(void)</i>

<i>{ </i>

<i> printf("hello, world/n");</i>

#### <i>} </i>

#### <i> CONVERTS TO 0S AND 1S</i>

####

#include <stdio.h>
{
printf("meow\n");
printf("meow\n");
printf("meow\n");

}
|terminal|
make cat
./cat
meow
meow
meow

we will use a loop to shorted repeats in code

int i = 3;
while (i > 0)
{
i--;
}

ex:

int i = 3;
while (i > 0)
{
printf("meow/n");
i--;

}

the -- symbol is the decrement operator, which is used to decrease the value of a variable by one
{

}
int i = 1
while (i <= 3)
{
printf("meow\n");
i++;
}
++ symbol is the increment operator, which is used to increase the value of a variable by 1

when you lose control of the program or there an infinite loop |control c| will be you friend

arguments --> function --> side effects

constant
const
you can use a variable that cannot be changed on you
variable never chnages value - use constant

comments
-// print n rows

\_it is note to self+

operators

-

*

/
%

, = and

integer - a data type used to store whole numbers (positive, negative, or zero) without a fractional or decimal component. The keyword int is used to declare an integer variable.

break;

if you need a loop to end eventually

integer overflow
-you can t cary the on enough 33rd bit
;not enough memory

0100=7
1000=8

//int uses 32 bits

(boeing 787
248 days boeing could lose all power
software counter over flow after 248 days of continuos power
boeing was using 32 bit int
count 10ths of seconds
after 248 days uyou use to many tenths it can overflow ans once it goes 0 it loses power

reboot plane - fix)

(pacman didnt anticipate anyone beating past level 256
when a kid reached 256 the screen started glitching spazz
pacman creator didnt create code for
{
if level == 256
printf("you win");
}
)

int / int gives int
-wont give the decimal point
print as a float
casting value ( (Ifloat) x / y);
"%.5f\n"
