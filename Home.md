Contract Name: AriEd
Overview
The AriEd smart contract is designed to facilitate transferring Ether to the contract owner. Ether sent to this contract's address will be immediately transferred to the contract's creator, designated as the owner.

Contract Address
[Include the address of the deployed smart contract on the blockchain once deployed.]

Supported Functions
1. Constructor
Description: Sets the contract creator as the owner upon deployment.
Usage: Automatically executed upon contract deployment.
2. receive() Function
Description: Automatically triggered when Ether is sent to the contract address.
Usage: Ether sent to this contract will be instantly transferred to the contract owner (the address that deployed the contract).
Usage Instructions
Accessing the Contract
To interact with this smart contract, you can use various blockchain interfaces like [list interfaces or platforms]. Here's how to connect:

Metamask:

Install the Metamask extension in your browser.
Navigate to [Contract Address].
Click 'Connect Wallet' and select your preferred wallet.
MyEtherWallet:

Go to MyEtherWallet website.
Access the 'Contracts' tab and input the contract address.
Connect your wallet to interact with the contract.
Interaction with the Contract
Sending Ether:
To send Ether to the contract, simply transfer Ether to the contract address using your wallet or any Ethereum-compatible interface.
Receiving Ether:
Upon sending Ether to the contract, the funds will be immediately transferred to the contract creator's address (the owner).
Important Notes
Ensure you have enough ETH to cover transaction fees when interacting with the contract.
Confirm the accuracy of the recipient address before sending Ether to the contract to avoid loss of funds.
Gas fees may vary based on network congestion; adjust gas settings accordingly.
Security Considerations
Permissions: Only the contract creator (deployer) can receive Ether sent to the contract.
Reentrancy: This contract does not contain any functions susceptible to reentrancy attacks.
