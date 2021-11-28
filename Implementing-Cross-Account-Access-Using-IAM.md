## What is it? 
* access services within a different ASW account through the use of IAM roles
* it's about architecture and security best practice

## Key steps in creating cross-account access
* trusted account vs trusting account (eg Dev, Prod)
1. create a new role from within the trusting account(Prod)
2. grant permissions of production to the newly created role
3. switch to the trusted account(Dev) and grant the role to developers.
4. testing config by switching to the role
