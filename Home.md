## Credential attributes

| Attribute     | Type     | Description                                                              |
|---------------|----------|--------------------------------------------------------------------------|
| id            | int      | The user’s unique ID.                                                    |
| name          | string   | The user’s username.                                                     |
| discriminator | string   | The user’s discriminator. This is given when the username has conflicts. |
| user          | string   | Name + '#' + discriminator                                               |
| created_at    | datetime | This is when the user’s Discord account was created.                     |

## References

[Why is not possible to get email from discord account](https://www.itgeared.com/how-to-get-someones-email-from-discord/#:~:text=To%20access%20it%2C%20open%20your,email%20associated%20with%20your%20Discord.)