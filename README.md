# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

int main() {
    // Step 3.1: Integer literal using %d
    printf("Integer literal: %d, Size: %zu bytes\n", 10, sizeof(10));

    // Step 3.2: Float literal using %f
    printf("Float literal: %f, Size: %zu bytes\n", 3.14f, sizeof(3.14f));

    // Step 3.3: Character literal using %c
    printf("Character literal: %c, Size: %zu bytes\n", 'A', sizeof('A'));

    // Step 3.4: String literal using %s
    printf("String literal: %s, Size: %zu bytes\n", "Hello C", sizeof("Hello C"));

    // Step 4: Stop
    return 0;
}
# Output:<img width="380" height="121" alt="image" src="https://github.com/user-attachments/assets/4bd6d459-451f-465c-be8b-4a3cfd2b2e12" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

// Step 3: Define a macro constant PI with value 3.14159 using #define
#define PI 3.14159

// Step 4: Inside main()
int main() {
    // Step 4.1 & 4.2: Declare and initialize a constant integer variable DAYS
    const int DAYS = 7;

    // Step 5: Display the values of PI and DAYS
    printf("Value of macro constant PI: %.5f\n", PI);
    printf("Value of constant variable DAYS: %d\n", DAYS);

    // Step 6: Stop
    return 0;
}
# Output:
<img width="340" height="62" alt="image" src="https://github.com/user-attachments/assets/e169ce40-c88e-4a46-b341-c33b198682e5" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

int main() {
    // Declare and initialize variables of different data types
    int num = 42;
    float fnum = 3.14f;
    double dnum = 3.14159265;
    char ch = 'A';

    // Display their values using printf()
    printf("Integer value: %d\n", num);
    printf("Float value: %.2f\n", fnum);
    printf("Double value: %.8lf\n", dnum);
    printf("Character value: %c\n", ch);

    return 0;
}
# Output:
<img width="237" height="107" alt="image" src="https://github.com/user-attachments/assets/bd400815-8cab-4b26-91d6-836f4284d4c2" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

int main() {
    // Step 3: Declare two integer variables a and b
    int a, b;

    // Step 4: Prompt the user to enter two integers and read the input using scanf()
    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Step 5: Perform arithmetic operations on a and b
    printf("\n--- Arithmetic Operations ---\n");
    printf("Sum (a + b): %d\n", a + b);
    printf("Difference (a - b): %d\n", a - b);
    printf("Product (a * b): %d\n", a * b);
    printf("Quotient (a / b): %d\n", a / b);
    printf("Remainder (a %% b): %d\n", a % b);

    // Step 6: Perform bitwise operations on a and b
    printf("\n--- Bitwise Operations ---\n");
    printf("AND (a & b): %d\n", a & b);
    printf("OR (a | b): %d\n", a | b);
    printf("XOR (a ^ b): %d\n", a ^ b);
    printf("Left Shift (a << 1): %d\n", a << 1);
    printf("Right Shift (a >> 1): %d\n", a >> 1);
    printf("NOT (~a): %d\n", ~a);
    printf("NOT (~b): %d\n", ~b);

    // Stop
    return 0;
}
# Output:
<img width="301" height="462" alt="image" src="https://github.com/user-attachments/assets/eace854b-c4be-4fca-9010-99387fd6d884" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
// Step 2: Include the standard input-output library
#include <stdio.h>

int main() {
    // Step 3: Input a character ch from the user
    char ch;
    printf("Enter a character: ");
    scanf(" %c", &ch);

    // Steps 4, 5, 6 & 7: Classify ch using nested ternary operators
    (ch >= '0' && ch <= '9')
        ? printf("Digit\n")
        : ((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z'))
            ? ((ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
                ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
                ? printf("Vowel\n")
                : printf("Consonant\n"))
            : printf("Special Symbol\n");

    // Step 8: Stop
    return 0;
}
# Output:
<img width="215" height="70" alt="image" src="https://github.com/user-attachments/assets/a43dadd2-828a-48ea-8428-4880c075c706" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


