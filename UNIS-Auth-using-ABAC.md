## Prerequisites

Install ABAC from http://abac.deterlab.net/

## Location
Currently ABAC as of 8 june 2016 is just present in auth branch in the file dataAuth.py

## Initial steps 
Initially generate the CN certificate for unis and periscope(dlt-web) instance

    mkdir /opt/cred`&& cd /opt/cred
    creddy --generate --cn unis
    creddy --generate --cn periscope

## Basic ABAC certificate handling

### Generating a key pair

    creddy --generate --cn <cnname>

### Assigning an attribute to a principal by another principal
Normally a main principal assigns attribute to each user 
Something A <- B.b1

    creddy --attribute --issuer <A_ID.pem> --key <A_private.pem> --role srand --subject-cert <B_ID.pem> --out <out.der>

### Delegating principal to another role
Creating a rule like A.a1 <- B.a2

    creddy --attribute --issuer <A_ID.pem> --key <A_private.pem> --role srand --subject-cert <B_ID.pem> --subject-role <somerole> --out <out.der>

### Verifying
Verification can be done by using crudge Webstart app on the folder of certificates.




