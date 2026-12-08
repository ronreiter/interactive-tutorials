Tutorial
--------

While loops are similar to for loops, but have less functionality. A while loop continues executing the while block as long as the
condition in the while remains true. For example, the following code will execute exactly ten times:

    int n = 0;
    while (n < 10) {
        n++;
    }

While loops can also execute infinitely if a condition is given which always evaluates as true (non-zero):

    while (1) {
       /* do something */
    }

### Loop directives

There are two important loop directives that are used in conjunction with all loop types in C - the `break` and `continue` directives.

The `break` directive halts a loop after ten loops, even though the while loop never finishes:

    int n = 0;
    while (1) {
        n++;
        if (n == 10) {
            break;
        }
    }

In the following code, the `continue` directive causes the `printf` command to be skipped, so that only even numbers are printed out:

    int n = 0;
    while (n < 10) {
        n++;

        /* check that n is odd */
        if (n % 2 == 1) {
            /* go back to the start of the while block */
            continue;
        }

        /* we reach this code only if n is even */
        printf("The number %d is even.\n", n);
    }

### Practice: Trace a remainder before changing its operands

What is the greatest common divisor (GCD) of 84 and 30? Euclid's algorithm replaces two positive integers with the second integer and the remainder. For example, `84 % 30` is `24`, so the next pair should be `(30, 24)`.

The program below tries to do that, but it prints `30`. Trace the first iteration: what values does `a % b` use after `a = b`? Fix the loop by saving the remainder in an `int` variable before changing either operand. Keep the condition `b != 0` so the loop stops before the divisor becomes zero.

    #include <stdio.h>

    int main(void) {
        int a = 84, b = 30;
        while (b != 0) {
            a = b;
            b = a % b;
        }
        printf("%d\n", a);
        return 0;
    }

#### Check your work

Print the saved remainder inside your corrected loop. For `84` and `30`, you should see `24`, `6`, then `0`. The last nonzero remainder, `6`, is the GCD. Try `35` and `64` next. To compare your trace step by step, enter the same pair in the [GCF calculator](https://theonlinecalculator.app/gcf-calculator/) and look at its Euclidean algorithm steps. Greatest common factor (GCF) is another name for GCD.

Exercise
--------

The `array` variable consists of a sequence of ten numbers. Inside the while loop, you must write two `if` conditions, 
which change the flow of the loop in the following manner (without changing the `printf` command):

* If the current number which is about to printed is less than 5, don't print it.
* If the current number which is about to printed is greater than 10, don't print it and stop the loop.

Notice that if you do not advance the iterator variable `i` and use the `continue` derivative, you will get stuck in an infinite loop.

Tutorial Code
-------------

    #include <stdio.h>

    int main() {
        int array[] = {1, 7, 4, 5, 9, 3, 5, 11, 6, 3, 4};
        int i = 0;

        while (i < 10) {
            /* your code goes here */

            printf("%d\n", array[i]);
            i++;
        }

        return 0;
    }

Expected Output
---------------

    7
    5
    9
    5

Solution
--------

    #include <stdio.h>

    int main() {
        int array[] = {1, 7, 4, 5, 9, 3, 5, 11, 6, 3, 4};
        int i = 0;

        while (i < 10) {
            if(array[i] < 5){
                i++;
                continue;
            }

            if(array[i] > 10){
                break;
            }

            printf("%d\n", array[i]);
            i++;
        }

        return 0;
    }
