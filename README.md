# EX-NO-13-MESSAGE-AUTHENTICATION-CODE-MAC

## AIM:
To implement MESSAGE AUTHENTICATION CODE(MAC)

## ALGORITHM:

1. Message Authentication Code (MAC) is a cryptographic technique used to verify the integrity and authenticity of a message by using a secret key.

2. Initialization:
   - Choose a cryptographic hash function \( H \) (e.g., SHA-256) and a secret key \( K \).
   - The message \( M \) to be authenticated is input along with the secret key \( K \).

3. MAC Generation:
   - Compute the MAC by applying the hash function to the combination of the message \( M \) and the secret key \( K \): 
     \[
     \text{MAC}(M, K) = H(K || M)
     \]
     where \( || \) denotes concatenation of \( K \) and \( M \).

4. Verification:
   - The recipient, who knows the secret key \( K \), computes the MAC using the received message \( M \) and the same hash function.
   - The recipient compares the computed MAC with the received MAC. If they match, the message is authentic and unchanged.

5. Security: The security of the MAC relies on the secret key \( K \) and the strength of the hash function \( H \), ensuring that an attacker cannot forge a valid MAC without knowledge of the key.

## Program:
```

#include <stdio.h>
#include <string.h>

unsigned int generateMAC(char *message, char *key)
{
    unsigned int hash = 5381;
    int i;

    for (i = 0; key[i] != '\0'; i++)
        hash = ((hash << 5) + hash) ^ key[i];

    for (i = 0; message[i] != '\0'; i++)
        hash = ((hash << 5) + hash) ^ message[i];

    return hash;
}

int main()
{
    char message[100], key[100];
    unsigned int mac1, mac2;

    printf("Enter the secret key: ");
    scanf("%99s", key);

    printf("Enter the message: ");
    scanf(" %99[^\n]", message);

    mac1 = generateMAC(message, key);

    printf("\nGenerated MAC: %u\n", mac1);

    mac2 = generateMAC(message, key);

    if (mac1 == mac2)
        printf("Message is authentic.\n");
    else
        printf("Message authentication failed.\n");

    return 0;
}
```


## Output:
<img width="1352" height="512" alt="image" src="https://github.com/user-attachments/assets/96752b78-bfb0-471f-b2fe-99c01d588661" />


## Result:
The program is executed successfully.
