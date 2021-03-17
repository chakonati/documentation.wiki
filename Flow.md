This is a decentralized single-user system.
It is not a platform or service provider.

The relay server and apps are built to only handle a single user who hosts their own relay server.

This means that every contact is essentially just a domain.

It's always multiple senders, one recipient for each relay server.

Let's say Alice has a relay server and the App.
Her friends can send her messages by using her domain "chat.alice.tld".
She can send messages to her friends by sending messages to **their** relay server, for example "chat.bob.tld" and "chat.kim.tld".

Bob wants to send a message:

Bob ---- send message ----> chat.alice.tld ---- relay to ----> Alice's phone

Alice wants to reply:

Alice ---- send message ----> chat.bob.tld ---- relay to ----> Bob's phone


App flow:

- User taps on "New chat"
- User enters domain, for example "chat.yourname.me"
- User proceeds
- App connects to relay server at "chat.yourname.me" (WebSocket)
- App registers identity key
- App registers pre key
- App registers ephermal keys
- App requests keys of recipient and prepares cryptography
- App opens chat
- User enters message
- User sends message
- App encrypts message using Signal protocol
- App sends encrypted message to relay server
- Relay server waits for the recipient to come online
- Recipient App and relay server set up encryption
- Recipient App receives messages from relay server
- Recipient chooses to "Share profile"
- Recipient app sends profile to sender app via sender relay server
- Sender can also choose to "Share profile", much in the same way the recipient can
- Recipient replies much the same way, except that the recipient does not need to create a new chat

One may choose to stay anonymous and communicate with the recipient without having a relay server.
This is where the anonymous flow comes in:

Anonymous flow (web app):
- Anon navigates to "chat.yourname.me" in the browser
- Web App establishes WebSocket connection
- Anon generates their keys and registers them for the current session only
- Anon retrieves recipient's keys from relay server
- Anon sends 
- Web App encrypts using Signal protocol and sends message to "chat.yourname.me"
- Relay server waits for the recipient to come online
- Recipient App and relay server set up encryption
- Recipient App receives messages from relay server
- Recipient replies with a message which is encrypted and routed through the relay server back to the web app
- Web App receives message and displays it

In this case we sacrifice a bit of decentralization by using only one relay server for bidirectional communication.

**Bidirectional messages only work with anonymous senders. For persistent chats, both parties MUST have a relay server in order to receive messages**

This also means that if only one-way communication is wanted, the sender does not need to host a relay server.
