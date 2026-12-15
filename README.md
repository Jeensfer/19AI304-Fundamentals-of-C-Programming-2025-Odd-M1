# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1 – Module 1 – FoC

## Ex.No: 1

**Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.**

**Date: 13/11/2026**

### Aim:
To build a C program that prints integer, float, character, and string literals on the console using the printf() function.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof():

- Integer literal using %d.
- Float literal using %f.
- Character literal using %c.
- String literal using %s.

Step 4: Stop.

### Program:
```c
#include<stdio.h>

int main()
{
    printf("Integer literal: %d\n", 10);
    printf("Size: %zu bytes\n", sizeof(10));

    printf("Float literal: %f\n", 3.14f);
    printf("Size: %zu bytes\n", sizeof(3.14f));

    printf("Character literal: %c\n", 'A');
    printf("Size: %zu bytes\n", sizeof('A'));

    printf("String literal: %s\n", "Hello C");
    printf("Size: %zu bytes\n", sizeof("Hello C"));

    return 0;
}
```

### Output:
<img width="304" height="258" alt="image" src="https://github.com/user-attachments/assets/334997e4-7c8d-4e2b-ae4d-47719b4a74b1" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 2

**Build a C program to display the value of a macro constant and a constant variable.**

**Date: 13/11/2026**

### Aim:
To build a C program that demonstrates the use of macro constants and constant variables.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Define a macro constant PI with value 3.14159 using #define.

Step 4: Inside main(), declare a constant integer variable DAYS and initialize it with the value 7.

Step 5: Use printf() to display the values of PI and DAYS.

Step 6: Stop.

### Program:
```c
#include<stdio.h>
#define PI 3.14159

int main()
{
    const int DAYS = 7;

    printf("Macro constant PI: %f\n", PI);
    printf("Constant variable DAYS: %d\n", DAYS);

    return 0;
}
```

### Output:

<img width="268" height="109" alt="image" src="https://github.com/user-attachments/assets/8304334e-7837-4cd0-b193-2d9dd29859a1" />

### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 3

**Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().**

**Date: 13/11/2026**

### Aim:
To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Inside main(), declare and initialize variables of types int, float, double, and char.

Step 4: Display their values using printf().

Step 5: Stop.

### Program:
```c
#include<stdio.h>

int main()
{
    int a = 10;
    float b = 3.14f;
    double c = 25.123456;
    char d = 'A';

    printf("Integer: %d\n", a);
    printf("Float: %f\n", b);
    printf("Double: %lf\n", c);
    printf("Character: %c\n", d);

    return 0;
}
```

### Output:
<img width="204" height="158" alt="image" src="https://github.com/user-attachments/assets/bb1834bc-503b-4aa5-9c93-9c7dc56b1b05" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 4

**Build a C program to perform arithmetic and bitwise operations on two integers entered by the user.**

**Date: 13/11/2026**

### Aim:
To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Declare two integer variables a and b.

Step 4: Prompt the user to enter two integers and read the input using scanf().

Step 5: Perform arithmetic operations on a and b:

- Sum (a + b)
- Difference (a - b)
- Product (a * b)
- Quotient (a / b)
- Remainder (a % b)

Step 6: Perform bitwise operations on a and b:

- AND (a & b)
- OR (a | b)
- XOR (a ^ b)
- Left shift (a << b)
- Right shift (a >> b)
- Bitwise NOT of a (~a) and b (~b)

Step 7: Display the results of all operations using printf().

Step 8: Stop.

### Program:
```c
#include<stdio.h>

int main()
{
    int a, b;

    printf("Enter two integers: ");
    scanf("%d%d", &a, &b);

    printf("\nArithmetic Operations:\n");

    printf("Addition: %d\n", a + b);
    printf("Subtraction: %d\n", a - b);
    printf("Multiplication: %d\n", a * b);

    if(b != 0)
    {
        printf("Division: %d\n", a / b);
        printf("Remainder: %d\n", a % b);
    }

    printf("\nBitwise Operations:\n");

    printf("AND: %d\n", a & b);
    printf("OR: %d\n", a | b);
    printf("XOR: %d\n", a ^ b);
    printf("Left Shift: %d\n", a << b);
    printf("Right Shift: %d\n", a >> b);
    printf("NOT of a: %d\n", ~a);
    printf("NOT of b: %d\n", ~b);

    return 0;
}
```

### Output:
<img width="281" height="457" alt="image" src="https://github.com/user-attachments/assets/2bf8f0a5-139b-4b0b-8c6b-1c6b0984601e" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.

---

## Ex.No: 5

**Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.**

**Date: 13/11/2026**

### Aim:
To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.

### Algorithm:
Step 1: Start.

Step 2: Include the standard input-output library.

Step 3: Input a character ch from the user.

Step 4: Check if ch is a digit ('0' to '9').

- If true, print "Digit" and go to Step 8.
- If false, go to Step 5.

Step 5: Check if ch is an alphabet letter ('A' to 'Z' or 'a' to 'z').

- If true, go to Step 6.
- If false, go to Step 7.

Step 6: Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).

- If true, print "Vowel" and go to Step 8.
- If false, print "Consonant" and go to Step 8.

Step 7: Print "Special Symbol".

Step 8: Stop.

### Program:
```c
#include<stdio.h>

int main()
{
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    (ch >= '0' && ch <= '9') ?
        printf("Digit") :

    ((ch >= 'A' && ch <= 'Z') ||
     (ch >= 'a' && ch <= 'z')) ?

        ((ch == 'a' || ch == 'e' || ch == 'i' ||
          ch == 'o' || ch == 'u' || ch == 'A' ||
          ch == 'E' || ch == 'I' || ch == 'O' ||
          ch == 'U') ?
            printf("Vowel") :
            printf("Consonant")) :

        printf("Special Symbol");

    return 0;
}
```

### Output:
<img width="226" height="120" alt="image" src="https://github.com/user-attachments/assets/612bcb70-e7ac-4194-9971-a7cdacbfea5b" />


### Result:
Thus, the program was implemented and executed successfully, and the required output was obtained.
