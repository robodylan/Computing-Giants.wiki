# THIS IS A WORK IN PROGRESS 

## Connecting to a server
1. Connect to a server on port 74
2. The server will then send you back a private key in the following format `ID:<private_key>` 
*example*
 `ID:V5jzcHMYu6`
3. This key will be used later for modifying the player tied to it  

  **note** *If you lose this key you will not be able to modify the player tied to it*

## Setting your username
1. Send the server a request in this format `setUsername:<private_key>:<username>` *example* `setUsername:V5jzcHMYu6:robodylan`
2. This will set the player's username with that private key to the username specified

## Getting player data
1. Send the server the following request `getPlayers:`
2. The server will send back a list of players in the following format  
`<username>:<level>:<public_key>\r\n`  
*example*  
`robodylan:5:92tlPWHz52`  
`technocf:12:EVhkc4he3k`  
`nozzregaming:2:536E7T1zqy`  
`webfluffy:7:MjGJX5Xz7I` 
3. This is used for checking updates on players  

## Setting current opponent
1. Send the server a request in the following format `attackPlayer:<key>:<opponents_key>` example `attackPlayer:V5jzcHMYu6:`
2. Your attacks will now be targeted towards the player associated with that public key

## Getting a MD5 Hash
1. Send the server a request in the following format `getOpponentsMD5:<key_guess>` example 

## Checking a key
1. Send the server a request in the following format `guessKey:<private_key>:<guess>` *example* `guessKey:V5jzcHMYu6:`
2. If the key is correct the player you were attacking's level will decrease by 1 and your level will increase by 1  

## API variables explained
`<username>` : A personal name for a users public_key  
`<private_key>` : Used privately between a client and the server for identification  
`<public_key>` : Used publicly between clients for identification  
`<level>` : The current security level of the player and the length of there secret key   
`<opponents_key>` : The public key of the player you want to attack  
`<guess>`: A key that matches the players MD5 when hashed