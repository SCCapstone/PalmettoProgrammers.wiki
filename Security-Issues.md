# Sensitive Information

## Overview

Our web app deals with sensitive user information. This includes passwords, emails, date of birth, first names, and last names. Safeguarding this data is crucial to ensure the privacy and security of our users. We also lower our risk by not making first and last names necassary to have an account. 

## Protection Measures

### 1. Password Security

We use hashing techniques to securely store passwords. This ensures that even in the event of a data breach, the actual passwords remain difficult to decipher.

### 2. Personal User Information Security

For the protection of personal user information, including names, date of birth, and email addresses, we implement two approaches:

- **Data in Transit Encryption:** Utilizing HTTPS, we encrypt data during transmission. This safeguards names, date of birth, and email addresses from interception.

- **Database Security:** While date of birth and email addresses may not be encrypted in the database, they are protected by authorization. Access is restricted, ensuring visibility only to the end user. Names, depending on user preferences, may be visible to other users if willingly shared.


# Possible attack vectors