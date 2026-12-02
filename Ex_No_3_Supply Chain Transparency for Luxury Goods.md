# Experiment 3: Supply Chain Transparency for Luxury Goods
# NAME: N.KANISHKA
# REGISTER NO: 212225230127
# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good is registered on-chain.
<img width="1920" height="1080" alt="Screenshot 2026-11-23 142837" src="https://github.com/user-attachments/assets/0e29bd11-1bf8-4a26-8954-a6071034dc64" />


Ownership is transferred at every checkpoint.
<img width="1920" height="1080" alt="Screenshot 2026-11-23 142856" src="https://github.com/user-attachments/assets/d3e686c9-e8f8-40e6-8ffa-634ea12440a8" />


Buyers can check the authenticity before purchasing.
<img width="1920" height="1080" alt="Screenshot 2026-11-23 142916" src="https://github.com/user-attachments/assets/63702011-a1ad-42b2-88ce-80ca8a07d75c" />


# High-Level Overview:
Helps prevent counterfeit luxury goods.


Teaches real-world supply chain use cases.

# RESULT : 
Thus, the experiment was successful.
