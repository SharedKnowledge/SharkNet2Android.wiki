[Working on it. Just a sketch, a collection of links and class names. We bring order in this mess asap.]

[SharkPKI](https://github.com/SharedKnowledge/SharkPKI/wiki) is a component. It is used as contact management in SN2 - implies: We have got a public key for any contact.
We know people only when we met them in person or received a certificate. Welcome to our small world.

[package net.sharksytem.pki.android](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/java/net/sharksystem/pki/android)

# Persons management
## Contacts
* PersonEditActivity - view and allows setting signing failure estimation

## Owner / User
* OwnerActivity - shows user information. Allows creating new certificates. Send credentials..
* OwnerCredentialSendActivity - dialog that allows users to send - leads to sendOnlineCredentialMessage().

# Certificates

## Credential exchange
A certificate is created once a peer receives a public key and a user (a human being) _certifies_ its (if it is a machine) or her/his _identity_.

* CredentialExchangeActivity presents a description and give choice to receive or send credentials

### send credential
* CredentialSendActivity - is created as a result of user interaction by OwnerActivity. 
Provides dialog that finally leads to a call to sendOnlineCredentialMessage() - start 
* CredentialViewActivity - presents received credential and asks for patience

### receive credential
* CredentialWaitToReceiveActivity simply asks user to wait - once received.
* CredentialViewActivity - presents received credential and asks for confirmation (or not)
* PersonAddReceivedCredentialsActivity - called with a received credential. Starts dialog, asks user whether to accept this credential and issue a certificate or not. Returns certificate -- maybe user can give that person another name.


## Exchange
