# POST /auth?user=john.doe@joh.hu&password=password

will give you a **token** which you then need to include in the header of any following request like so:
`Authorization: Bearer` **token**