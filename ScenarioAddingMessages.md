The following is supposed to establish some scenarios that might occur when a user tries to add a message. The scenarios are backed by android test inside the android test folder. They assume the user completed the set up by typing in a name on first start up.

## Set Up

Before adding messages some things need to be set up. In the case of adding messages, a user has to be in a channel. To create a new channel one has to:

1. Click "Add Channel" in the channel list
2. Fill in the necessary fields
3. Click "Add" to add the channel
4. Click on the channel to enter the channel view

<p float="left">
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" /> 
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>
<p float="left">
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>

Inside the channel view all added messages are displayed and additional ones can be created.

## Scenario 1: Sending a message to anybody

1. Click "Add Message" in the channel view
2. Inside the EditText type the message
3. Click the button "To Anybody". The recipient should be displayed as "anybody"
4. Click "Send" to add the message
5. The message should now be displayed in the channel view

<p float="left">
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" /> 
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>
<p float="left">
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>

## Scenario 2: Sending a signed message to anybody

1. Click "Add Message" in the channel view
2. Inside the EditText type the message
3. Click the button "To Anybody". The recipient should be displayed as "anybody"
4. Click the checkbox "sign" to sign the message. The box should now be checked
5. Click "Send" to add the message
6. The message should now be displayed in the channel view

<p float="left">
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" /> 
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>
<p float="left">
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>

## Scenario 3: Abort the contact selection - send to anybody

1. Click "Add Message" in the channel view
2. Inside the EditText type the message
3. Click "Select" to select a contact
4. Inside the contacts list, select a contact by clicking it
5. Click "Abort" to return to adding the message
6. The recipient should be unchanged
7. Click "Send" to add the message
8. The message should now be displayed in the channel view

<p float="left">
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" /> 
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>
<p float="left">
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
  <img src="/img1.png" width="100" />
  <img src="/img1.png" width="200" />
</p>