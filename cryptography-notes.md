# Cryptography Basics

## 1. What is cryptography?
Cryptography uses mathematical techniques to protect information, support authentication and help verify data integrity.

## 2. Symmetric encryption
Symmetric encryption uses the same secret key to encrypt and decrypt data.

- Advantage: generally fast and suitable for large amounts of data.
- Challenge: the secret key must be shared and protected securely.
- Examples: AES.

## 3. Asymmetric encryption
Asymmetric cryptography uses a related public key and private key.
- Public key: can be shared.
- Private key: must be kept secret.
- Uses include key exchange, digital signatures and encryption in suitable schemes.
- Examples: RSA and elliptic-curve cryptography.

In many secure protocols, asymmetric cryptography helps authenticate parties or establish shared secrets, while symmetric encryption protects the bulk data.

## 4. Hashing
A cryptographic hash function maps input data to a fixed-length digest.

- Hashing is designed to be one-way; it is not encryption and has no decryption key.
- A small input change should produce a substantially different digest.
- MD5 is considered cryptographically broken and should not be used for security-sensitive integrity or password storage.
- SHA-256 is part of the SHA-2 family and is widely used for integrity checks.
- Passwords should be stored using dedicated password-hashing schemes with salts, such as Argon2id, scrypt, bcrypt or PBKDF2, not a plain fast hash.

### Example: calculate SHA-256
```bash
printf 'hello\n' > message.txt
sha256sum message.txt
```

## 5. Digital certificates and SSL/TLS
A digital certificate binds an identity (such as a domain name) to a public key. A trusted certificate authority signs certificates.

TLS (Transport Layer Security) protects data in transit and supports authentication and integrity. HTTPS is HTTP carried over TLS. SSL is obsolete; modern systems use TLS.

## 6. OpenSSL hands-on: encrypt and decrypt a practice message
This example uses AES-256-CBC with a password-derived key and a random salt. It is a learning demonstration; for new application designs, use authenticated encryption such as AES-GCM or ChaCha20-Poly1305.

Create a sample message:
```bash
printf 'ApexPlanet Task 1 cryptography practice' > message.txt
```

Encrypt it:
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out message.enc
```
OpenSSL will prompt for a password. Use a practice password, not a real account password.

Decrypt it:
```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in message.enc -out decrypted.txt
```
Enter the same password when prompted.

Compare:
```bash
cat decrypted.txt
diff message.txt decrypted.txt
```
If `diff` prints nothing and exits successfully, the files match.

## 7. Useful OpenSSL commands
```bash
openssl version
openssl dgst -sha256 message.txt
```

Do not upload private keys, passwords, secret files or sensitive personal information to GitHub.
