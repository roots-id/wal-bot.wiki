# Discord Social Credential

Discord is widely used in the Cardano and Catalyst communities. On the other side, ATALA Prism DIDs are taking momentum on many projects. How can those identities be linked together?

This is the design of Discord Social Credentials. The goal is to create a credential that can link a Discord account to a DID. This will allow the issuance of a credential that can be used outside the Discord platform to prove that a DID controller also owns a Discord account. 

## Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  actor U as User 
  participant M as Mediator 
  participant RW as RootsWallet
  
  participant DC as Discord
  participant WB as WalBot
  participant WA as Controller<br>Business Logic + WalAgent
  

  U ->> DC: Sends a message to WalBot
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
## Steps

1) The user sends a message to WalBot through Discord. It can be a direct message (DM) or a channel message tagging WalBot. 
2) WalBot receives the message with the onMessage event. The message can be anything, except a command. A command message is a string that starts with a slash (/) and contains the name of the command.
3) WalBot replies in a DM to the user with instructions to request the verifiable credential.
4) The user reads the instructions
5) The user sends a command message to WalBot requesting the credential. In this case, the command is /issue-credential.
6) The command message is received by WalBot with the onMessage event.
7) WalBot uses the discord API to get the user's metadata (username, discriminator, id, etc). The metadata is sent to the Controller as part of the request for an OOB Invitation.
8) The Controller receives the request for an OOB Invitation and stores the user's metadata in a database. The metadata is linked to the invitation pthid. The pthid is a unique identifier for the invitation thread.
9) The Controller returns the OOB Invitation to WalBot in url format.
10) WalBot replies in a DM to the user with the OOB Invitation in a QR Code Format (WalBot makes the transformation). 
11) The user reads the instructions 
12) The user activates the QR Scan functionality in RootsWallet.
13) RootsWallet scans the QR Code 
14) RootsWallet forwards the invitation to the Mediator.
15) The Mediator executes the [issue credential protocol](https://github.com/roots-id/wal-agent/wiki/Documentation#issue-credential) with the Controller.
## Credential attributes

The credential attributes are defined in the table below:

| Attribute     | Type     | Description                                                              |
|---------------|----------|--------------------------------------------------------------------------|
| id            | int      | The user’s unique ID.                                                    |
| name          | string   | The user’s username.                                                     |
| discriminator | string   | The user’s discriminator. This is given when the username has conflicts. |
| user          | string   | Name + '#' + discriminator                                               |
| created_at    | datetime | This is when the user’s Discord account was created.                     |

## References

[Why is not possible to get email from discord account](https://www.itgeared.com/how-to-get-someones-email-from-discord/#:~:text=To%20access%20it%2C%20open%20your,email%20associated%20with%20your%20Discord.)