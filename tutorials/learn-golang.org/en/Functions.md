Tutorial
--------
Functions provide a way to divide your code into logical blocks and reuse them minimising the time and effort and improve the managability of the code. 

## Functions in Go

Functions in golang are defined using the `func` keyword. 

The syntax to define a function in go

    func <name of the function> (<inputs to the function>) (<datatypes of return values from the function>) {
        // your code here
    }

Let's write a add function using this syntax

    func add (a int, b int) int {
        return a + b
    }

## How to call a function in your code

Calling a function is as easy as writing the function name and giving it the arguments. Now for an example let's call our add function in the main method.

    package main

	import "fmt"

	func main() {
		sum := add(3, 5)

        fmt.Println(sum)        // prints 8
	}

Go also lets you ignore specific fields in the return values using the `_` variable. 

    package main

	import "fmt"

    func sumAndDiff (a int, b int) (int, int) {
        return a + b, a - b
    }

	func main() {
		sum, _ := sumAndDiff(5, 3)      // the 2nd variable is ignored and not used

        fmt.Println(sum)                // prints 8
	}


With a named result, a bare `return` returns the current value of the result variable. In this example, `return` is equivalent to `return sum`. Use bare returns in short functions where the result is easy to follow.

    package main

	import "fmt"

    func add(a int, b int) (sum int) {
        sum = a + b
        return
    }

	func main() {
		sum := add(3, 5)

        fmt.Println(sum)                // prints 8
	}


Exercise
--------
In this exercise, you will be given an integer slice as a input. Write a function with name `sumAll` that loops through all the numbers in the slice and returns the sum of the numbers. 

Tutorial Code
-------------
package main

import "fmt"

// your code here

func main() {
    list := []int{1, 2, 3, 4, 5, 6}

    fmt.Println(sumAll(list))
}

Expected Output
---------------
21

Solution
--------
package main

import "fmt"

func sumAll(list []int) int {
    sum := 0

    for _, value := range list {
        sum = sum + value
    }
    
    return sum
}

func main() {
    list := []int{1, 2, 3, 4, 5, 6}

    fmt.Println(sumAll(list))
}
