# EX.NO 4 : VIGENERE-CIPHER

## IMPLEMETATION OF VIGENERE CIPHER
 

## AIM:

To implement the Vigenere Cipher substitution technique using C program.

## DESCRIPTION:

To encrypt, a table of alphabets can be used, termed a tabula recta, Vigenère square,or Vigenère table. It consists of the alphabet written out 26 times in differnt rows, each alphabet shifted cyclically to the left compared to the previous alphabet, corresponding to the 26 possible Caesar ciphers. At different points in the encryption process, the cipher uses adifferent alphabet from one of the rows. The alphabet used at each point repeating keyword.depends on a Each row starts with a key letter. The remainder of the row holds the letters A to Z. Although there are 26 key rows shown, you will only use as many keys as there are unique letters in the key string, here just 5 keys, {L, E, M, O, N}. For successive letters of the message, we are going to take successive letters of the key string, and encipher each message letter using its corresponding key row. Choose the next letter of the key, go along that row to find the column heading that	atches the message character; the letter at the intersection of
[key-row, msg-col] is the enciphered letter.


## ALGORITHM:

STEP-1: Arrange the alphabets in row and column of a 26*26 matrix.<br>
STEP-2: Circulate the alphabets in each row to position left such that the first letter is attached to last.<br>
STEP-3: Repeat this process for all 26 rows and construct the final key matrix.<br>
STEP-4: The keyword and the plain text is read from the user.<br>
STEP-5: The characters in the keyword are repeated sequentially so as to match with that of the plain text.<br>
STEP-6: Pick the first letter of the plain text and that of the keyword as the row indices and column indices respectively.<br>
STEP-7: The junction character where these two meet forms the cipher character.<br>
STEP-8: Repeat the above steps to generate the entire cipher text.<br>


## PROGRAM:
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char text[100], key[100], cipher[100], decrypted[100];
    int i, j, len, keylen;

    printf("Enter plaintext: ");
    scanf("%s", text);

    printf("Enter keyword: ");
    scanf("%s", key);

    len = strlen(text);
    keylen = strlen(key);

    // Encryption
    for(i=0; i<len; i++) {
        char t = toupper(text[i]);
        char k = toupper(key[i % keylen]);
        cipher[i] = ((t - 'A') + (k - 'A')) % 26 + 'A';
    }
    cipher[len] = '\0';
    printf("Encrypted Text: %s\n", cipher);

    // Decryption
    for(i=0; i<len; i++) {
        char c = cipher[i];
        char k = toupper(key[i % keylen]);
        decrypted[i] = ((c - k + 26) % 26) + 'A';
    }
    decrypted[len] = '\0';
    printf("Decrypted Text: %s\n", decrypted);

    return 0;
}
```

## OUTPUT:
<img width="1525" height="836" alt="image" src="https://github.com/user-attachments/assets/f1ea0c5b-fb61-404c-a32d-4d12783db441" />




## RESULT:
Vigenere Cipher substitution technique has been implemented using C program.
