
# njwt -> Nirmal Json web token 

## 1. My own implementation of json web token
This project is for purley learning purpose. Through this project I am trying to learn more about computer cryptography and how stateless tokens work. Learn different cryptography techniques and use them. I will implement njwt in go lang and use in one of my real project menmo.


## 2. What is jwt and how does a jwt token work ?

jwt which stands for json webtoken is a stateless token with three parts. The structure of a standard jwt token is as follows:

Header.Playload.Signature


### Header:
This includes things like which algorithm is used for example:
Information about the jwt token.
{
"alg":"RSA"
"type":"JWT"
{

### Playload:
This part of the jwt token is also called claim. As this is the part which contains the data about the user or clinet.
Example:
{
"user_name":"some_one",
"roles":"admin"
}


Signature:
This is the part which is most important for a jwt to work securely this is a genereated has form header and playload which works as a signature.

example of some jwt includes:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6Ik5pcm1hbCIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxOTk5OTk5OSwiZXhwIjoxNzIwMDAzNTk5fQ.
nH8X7z6qY0F6vJzXv3p5d9QvY9m4L5KqX2w8gH1fW9A
```


> [!note]
> The important thing is that the playload and header in jwt token are not encrypted insted encoded to base64 url char as for compat and easy tranmission over http as they are passed as a header. So anyone who know the encoding scheme which in this case is base64 can decoede what is inside jwt.


> [!note]
> So now the question is if you can see what is inside jwt token then what makes it secure. well that is where the signature comes in to place.  

even though you can see what is the data inside a jwt token you cannot chagne the playload let's say here is a jwt token

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6Ik5pcm1hbCIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxOTk5OTk5OSwiZXhwIjoxNzIwMDAzNTk5fQ.
nH8X7z6qY0F6vJzXv3p5d9QvY9m4L5KqX2w8gH1fW9A
```

which if decoded contains claim  like this:
{
"user_name":"normal_user",
"roles":"user"
}


now some attacker tries to change this to:


{
"user_name":"admin",
"roles":"admin"
}

which then gets encoded to base64 and now a attacker sends this as a token.

if attacker send this token this won't work as the signature part won't match what is expected 


## 3. How jwt signature works (Security layer of jwt token)

### Complete jwt verification process

Below is a diagram showing how a jwt token verification works:

```mermaid
flowchart TD
    A[Server<br/>receives JWT token]
    B[Split token into<br/>three parts]
    C[Header]
    D[Payload]
    E[Signature]
    F[Create<br/>Header.Payload]
    G[Recompute signature<br/>using the server's<br/>secret/private key]
    H{Do the signatures<br/>match?}
    I[Token is<br/>valid]
    J[Token is<br/>invalid]

    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    F --> G
    E --> H
    G --> H
    H -->|Yes| I
    H -->|No| J
```

here the signature generation part is doen cryptographly which we are going to learn in later chapter in details how each algorith works.


## 4. Uses of cryptography in jwt token
