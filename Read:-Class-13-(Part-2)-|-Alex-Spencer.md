# Read: Class 13 (Part 2) | Alex Spencer

## Article 1: Introduction to JSON Web Tokens

### Material(s): https://jwt.io/introduction/

#### What is a JSON Web Token? 
- Secure transfer of information between JSON objects. It is an open standard, compact, and self-defined. 
- The transfer comes with a digital signature, using a public or a private key. 
- Signed tokens in particular are a way to verify the **integrity** of the claims within the token. On the contrary, encrypted tokens aim to **hide** the claims inside of the token. 

#### When to use JSON Web Tokens
- Authorization & Authentication! 

#### JSON Web Token Structure
- Three parts, separated by `dots`: Header, Payload, Signature. Example - `xxxxx.yyyyy.zzzzz`
- When you put the three parts together, you get something that looks like the below: 
![](https://cdn.auth0.com/content/jwt/encoded-jwt3.png)