##

```mermaid
sequenceDiagram
  autonumber
  actor U as User 
  participant M as Mediator 
  participant RW as RootsWallet
  
  participant DC as Discord
  participant WB as WalBot
  participant WA as Controller<br>Business Logic + WalAgent
  

  U ->> DC: Sends a message to WalBot (via Discord)
  DC->> WB: Forwards message (onMessage event)
  WB->> DC: Replies with instructions in a DM to the user
  U->> DC: Reads instructions
  U->> DC: Sends a message to WalBot requesting a credential
  DC ->> WB: Forwards request (onMessage event)
  WB->> WA: Request an OOB Invitation<br>and provides user's discord metadata 
  WA ->> WA: Store the user's metadata and links it to the invitation pthid
  WA->> WB: Returns an OOB Invitation
  WB->> DC: Replies with a QR OOB invitation in a DM to the user
  U->> DC: Reads invitation instructions
  U->> RW:  Activates QR Scan funcionality
  RW->> DC: Scan Invitation (QR Code)
  RW->> M: Forward Invitation
  note over M, WA: Execute issue credential protocol

   
```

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