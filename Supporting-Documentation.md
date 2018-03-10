## Algorithms
### Bcrypt Password Hashing
In order to secure a user's password, the password itself cannot be saved in the database. Rather, a hashed version of the password will be save. The algorithm selected for this will be a bcrypt hash as this is a standard method for storing user passwords in a database. This algorithm is secure as it takes longer than the alternatives (e.g. sha1), which prevents from attempting to find the password with brute force. Also, the salt used in creating the hash is generated instead of being static, which farther increases the security of the password.

## DB Schemas and File Formats
Currently have the previous system's database schema, however, the new database schema is still being designed by those in charge of the database maintenance. 