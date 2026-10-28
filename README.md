# HILL CIPHER
HILL CIPHER
EX. NO: 3 AIM:
 
IMPLEMENTATION OF HILL CIPHER
 
## To write a C program to implement the hill cipher substitution techniques.

## DESCRIPTION:

Each letter is represented by a number modulo 26. Often the simple scheme A = 0, B
= 1... Z = 25, is used, but this is not an essential feature of the cipher. To encrypt a message, each block of n letters is  multiplied by an invertible n × n matrix, against modulus 26. To
decrypt the message, each block is multiplied by the inverse of the m trix used for
 
encryption. The matrix used
 
for encryption is the cipher key, and it sho
 
ld be chosen
 
randomly from the set of invertible n × n matrices (modulo 26).


## ALGORITHM:

STEP-1: Read the plain text and key from the user. STEP-2: Split the plain text into groups of length three. STEP-3: Arrange the keyword in a 3*3 matrix.
STEP-4: Multiply the two matrices to obtain the cipher text of length three.
STEP-5: Combine all these groups to get the complete cipher text.

## PROGRAM 
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main()
{
    char p[100];
    int k[3][3], i, j, n, a, b, c, x;

    printf("Enter Plain Text: ");
    scanf("%99s", p);

    printf("Enter 3x3 Key Matrix:\n");
    for(i = 0; i < 3; i++)
        for(j = 0; j < 3; j++)
            scanf("%d", &k[i][j]);

    n = strlen(p);

    for(i = 0; i < n; i++)
        p[i] = toupper(p[i]);

    printf("Encrypted Text: ");

    for(i = 0; i < n; i += 3)
    {
        a = p[i] - 'A';
        b = (i+1 < n) ? p[i+1] - 'A' : 23;
        c = (i+2 < n) ? p[i+2] - 'A' : 23;

        x = (k[0][0]*a + k[0][1]*b + k[0][2]*c) % 26;
        printf("%c", x + 'A');

        x = (k[1][0]*a + k[1][1]*b + k[1][2]*c) % 26;
        printf("%c", x + 'A');

        x = (k[2][0]*a + k[2][1]*b + k[2][2]*c) % 26;
        printf("%c", x + 'A');
    }

    printf("\n");
    return 0;
}
```

## OUTPUT
<img width="1043" height="892" alt="image" src="https://github.com/user-attachments/assets/7efdc187-5663-4276-8433-dd1c5050fe23" />

## RESULT

The Hill Cipher encryption technique was implemented successfully in C. The program accepts the plaintext and a 3×3 key matrix from the user and displays the corresponding ciphertext.

