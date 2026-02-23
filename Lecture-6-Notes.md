### Cryptography
The process of converting plain readable text into a secret unreadable text, called ciphertext

### Transposition
Information (bits, bytes, characters) moved to another location

### Substitution
Information (bits, bytes, characters) substituted for others

## Symmetric
One key for encrypt and decrypt

Stream: data bit by bit (RC4)
Block: data block by block (DES, 3DES, AES (the standard 256), etc...)

### Issues
* If one key is compromised, than all the data loses confidentiality.

### Asymmetric
Public key: Freely shared with everyone
Private key: Needs to be kept secret at all costs

Work as a pair, one encrypts the other decrypts.

Confidentiality and authenticity gotten at once with this method.

Diffie-Hellman does key distribution
RSA is the most widely used.

Slower, but more secure.

Public key infrastructure gives out information about the public key.


### Hash Functions
Message digest, check sums, one way functions
Cannot reconstruct the data from a hash value
MD5, SHA, MAC are the popular ones
MAC has secret key too

Attacks:
Ciphertext-only
Known-plaintext
Chosen-plaintext
Brute Force
Frequency Analysis