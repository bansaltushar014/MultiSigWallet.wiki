### Idea

This is a multi-signature wallet in which to sign a transaction at least 3 valid owners are required. The first valid owner is the address that deploys the contract to the network. 
     The deployer of the contract becomes the creator and one of the valid owners of the wallet. The creator can add other addresses to make them the valid owner of the wallet. 
     Before creating any transaction one of the valid Owner need to deposit some ether to the smart contract. 

### Screenshots

![GanachePic](https://user-images.githubusercontent.com/51528049/103766489-ebdc1780-5044-11eb-8882-e855cb60703d.PNG)

Ganache is use to create local blockchain and when you open your Ganache, its RPC Server should be at 7545. After that instead of "truffle compile", use "npx truffle compile" followed by "npx truffle migrate". 

![multi](https://user-images.githubusercontent.com/51528049/103766545-ff877e00-5044-11eb-9a2f-a0d3901c297c.png)

When you will run "npm start", the browser will open metamask and will ask to connect. Use localhost:7545 to connect in metamask. After the successful connection, your address as the creator will be shown on the page. 
    Create owners will take the address and that address will become one of the validators to sign the transaction. Add Ether to deposit to the smart contract. 

![multi2](https://user-images.githubusercontent.com/51528049/103766561-07472280-5045-11eb-883f-3fa1fba8f155.PNG)

Address to remove can be run by only the creator of the wallet. Once the address is removed as validator then that address can't perform any action on the wallet. 

![multi3](https://user-images.githubusercontent.com/51528049/103766576-0e6e3080-5045-11eb-90a0-0f75a5fa44ee.PNG)

Create a transaction means to send a transaction. Any valid address can create a transaction and the amount will be deducted from the wallet only.
Sign the transaction will take the index of transaction and 3 valid addresses are required to complete a transaction.  

![multi4](https://user-images.githubusercontent.com/51528049/103766601-15953e80-5045-11eb-9faa-0f403a9df0df.PNG)

Pending transactions will take an index to check the details of the pending transaction. How many validators has signed the transaction and what the amount getting send to which address. 

### Demo

https://user-images.githubusercontent.com/51528049/103773613-585d1380-5051-11eb-8834-15bf2e0471c0.mp4

### Smart Contract
[Please take a look](https://github.com/bansaltushar014/MultiSigWallet/tree/master/contracts)