# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  Formulate a C program to convert a given decimal number into its binary equivalent and display it.
# Date : 
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:#include <stdio.h>

int main() {
    int decimalNum;
    int binaryNum[32]; // Array to store binary digits (up to 32-bit integer)
    int i = 0;

    // 1. Input the decimal number
    printf("Enter a positive decimal integer: ");
    scanf("%d", &decimalNum);

    // Handle the edge case where the input is 0
    if (decimalNum == 0) {
        printf("Binary equivalent: 0\n");
        return 0;
    }

    // 2. Convert decimal to binary by repeatedly dividing by 2
    int temp = decimalNum;
    while (temp > 0) {
        binaryNum[i] = temp % 2; // Store the remainder (0 or 1)
        temp = temp / 2;         // Update the number by dividing by 2
        i++;
    }

    // 3. Display the binary array in reverse order
    printf("Binary equivalent of %d: ", decimalNum);
    for (int j = i - 1; j >= 0; j--) {
        printf("%d", binaryNum[j]);
    }
    printf("\n");

    return 0;
}

# Output:<img width="1750" height="735" alt="image" src="https://github.com/user-attachments/assets/07f5c421-faf0-473b-9385-4c1c8b0fd3bd" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:#include <stdio.h>

int main() {
    int rows, cols;
    int matrix[10][10];
    int saddleFound = 0;

    // 1. Read matrix dimensions
    printf("Enter number of rows and columns (max 10): ");
    scanf("%d %d", &rows, &cols);

    // 2. Read matrix elements
    printf("Enter the elements of the matrix:\n");
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            scanf("%d", &matrix[i][j]);
        }
    }

    // 3. Find the saddle point
    for (int i = 0; i < rows; i++) {
        // Assume the first element of the current row is the minimum
        int minRow = matrix[i][0];
        int colIndex = 0;

        // Find the minimum element in the current row
        for (int j = 1; j < cols; j++) {
            if (matrix[i][j] < minRow) {
                minRow = matrix[i][j];
                colIndex = j;
            }
        }

        // Check if this minimum element is the maximum in its column
        int k;
        for (k = 0; k < rows; k++) {
            if (matrix[k][colIndex] > minRow) {
                break; // Found a larger element in the same column
            }
        }

        // If the loop completed without breaking, it's a saddle point
        if (k == rows) {
            printf("Saddle point found at row %d, column %d (0-indexed: [%d][%d]) with value: %d\n", 
                   i + 1, colIndex + 1, i, colIndex, minRow);
            saddleFound = 1;
        }
    }

    // 4. If no saddle point exists
    if (!saddleFound) {
        printf("No saddle point exists in the given matrix.\n");
    }

    return 0;
}

# Output:<img width="1767" height="731" alt="image" src="https://github.com/user-attachments/assets/361f470a-f927-4f36-a979-d4debf3c96fd" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:#include <stdio.h>
#include <string.h>

int main() {
    char str[100];
    int left, right;
    char temp;

    // 1. Read the string from the user (including spaces)
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    // Remove the trailing newline character added by fgets, if present
    str[strcspn(str, "\n")] = '\0';

    // 2. Initialize pointers at the start and end of the string
    left = 0;
    right = strlen(str) - 1;

    // 3. Swap characters moving inward until the pointers meet
    while (left < right) {
        temp = str[left];
        str[left] = str[right];
        str[right] = temp;

        left++;
        right--;
    }

    // 4. Display the reversed string
    printf("Reversed string: %s\n", str);

    return 0;
}

# Output:<img width="1757" height="727" alt="image" src="https://github.com/user-attachments/assets/64f075b5-0a2f-4707-b6d9-c50fa78b939b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:#include <stdio.h>
#include <string.h>

int main() {
    char str[200];
    int freq[256] = {0}; // Array to store counts for all 256 ASCII characters

    // 1. Read the string from the user
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    // Remove the trailing newline character added by fgets, if present
    str[strcspn(str, "\n")] = '\0';

    // 2. Count the frequency of each character
    for (int i = 0; str[i] != '\0'; i++) {
        unsigned char ch = str[i]; // Cast to unsigned char to safely index 0-255
        freq[ch]++;
    }

    // 3. Display the frequency of each character that appeared
    printf("\nCharacter Frequencies:\n");
    for (int i = 0; i < 256; i++) {
        if (freq[i] > 0) {
            printf("'%c' : %d\n", i, freq[i]);
        }
    }

    return 0;
}

# Output:<img width="1572" height="687" alt="image" src="https://github.com/user-attachments/assets/8ee94aef-8f38-4419-a19e-4c14e3eda9a3" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:#include <stdio.h>
#include <string.h>

int main() {
    char str[500];
    char words[100][50]; // 2D array to store up to 100 words, each up to 49 chars
    int wordCount = 0;

    // 1. Read the full line of text from the user
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);

    // Remove the trailing newline character added by fgets, if present
    str[strcspn(str, "\n")] = '\0';

    // 2. Tokenize the string into individual words using spaces/tabs as delimiters
    char *token = strtok(str, " \t");
    while (token != NULL) {
        int isDuplicate = 0;

        // Check if the current word already exists in our unique words array
        for (int i = 0; i < wordCount; i++) {
            if (strcmp(words[i], token) == 0) {
                isDuplicate = 1;
                break;
            }
        }

        // If it is not a duplicate, store it in the array
        if (!isDuplicate) {
            strcpy(words[wordCount], token);
            wordCount++;
        }

        // Move to the next word
        token = strtok(NULL, " \t");
    }

    // 3. Display the string with only unique words
    printf("String after removing duplicate words:\n");
    for (int i = 0; i < wordCount; i++) {
        printf("%s", words[i]);
        if (i < wordCount - 1) {
            printf(" "); // Print space between words, avoiding a trailing space
        }
    }
    printf("\n");

    return 0;
}

# Output:<img width="1765" height="722" alt="image" src="https://github.com/user-attachments/assets/337aecf3-9194-4810-a429-c5cc0e6dc4df" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

