## Prerequisites

Install ABAC from http://abac.deterlab.net/

## Location
Currently ABAC as of 8 june 2016 is just present in auth branch in the file dataAuth.py

## Initial steps 
Initially generate the CN certificate for unis and periscope(dlt-web) instance

    mkdir /opt/cred`&& cd /opt/cred
    creddy --generate --cn unis
    creddy --generate --cn periscope

    creddy --attribute --issuer unis_ID.pem --key unis_private.pem --role landsat --subject-cert periscope_ID.pem --out unis_periscope_landsat.pem ;;; This is done since there are exnodes existing with landsat secToken in the data already

## Current Dlt-web status
* Master and auth branch has same code *
Currently all the code is present in `authHelper.js`. It assumes the existence of dir `/opt/cred` with adequate permissions. On signup, it creates a temporary key pair and assigns it `periscope.read` attribute which creates a certificate file (in .der format) , the key pair and certificates are stored in mongodb.

## Unis status 
* Currently present only in auth branch * 
All the relevant code is present in dataAuth.py file and is enabled by `PP_MODULES.append(('periscope.filters.dataAuth','DataAuth'))` in settings.py . Accordingly it expects a /login POST from the application first and then uses secure cookies to maintain session.


## Testing the whole flow out
General idea is to map periscope.read -> unis.landsat 
where first part is signers name and second part is the attribute.
For this we create a certificate as

     creddy --attribute --issuer unis_ID.pem --key unis_private.pem --role landsat --subject-cert periscope_ID.pem --subject-role read --out unis_landsat__periscope_read.pem

The resulting file is added to the `/opt/cred` directory which creates the rule.
Now we do the following :
- send a POST request with `userPublicKey` and `userCert` for the user using user certificate and his attribute cert. Basically you can directly create the certificates like this and try it : 

    creddy --generate random
    creddy --attribute --issuer periscope_ID.pem --key periscope_private.pem --role read --subject-cert random_ID.pem --out random_periscope_read.pem

or signup a user and copy the keys and attribute certs from mongo. (There is a chance that the basic flow already works like this, i.e show some extra data for logged in users - need to test it - can do by just adding a secToken : ['landsat'] to some data and make it invisible in browser and then login and check **Needs verification**) 

- Then send a request to `/exnodes` and now you can access records with `secToken : ['landsat']` in it

## Basic ABAC certificate handling glossary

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




