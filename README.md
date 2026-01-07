# ERC20 Token Deployment Using Remix (Bonus Task)

**Name:** N. Blessy  
**Task Type:** Bonus Task – ERC20 Token  
**Platform:** Remix Ethereum IDE  

---

## Overview

This project demonstrates the creation, deployment, and interaction of a custom **ERC20 token** using **Remix Ethereum IDE**.  
The smart contract is written in **Solidity (v0.8.x)** and deployed on **Remix VM (Osaka)**.

The task covers:
- Compiling an ERC20 smart contract
- Deploying the contract
- Checking balances
- Transferring tokens
- Approving allowance
- Using transferFrom functionality

All steps are verified with screenshots.

---

## Technologies Used

- Solidity (v0.8.x)
- Remix Ethereum IDE
- Remix VM (Osaka)
- Git & GitHub

---

## Project Structure

erc20-token-remix/
│
├── MyToken.sol
├── README.md
└── screenshots/
├── step1_compile.png
├── step2_deploy.png
├── step3_balanceOf.png
├── step4_transfer.png
├── step5_approve.png
└── step6_transferFrom.png

---

## Step-by-Step Execution

### Step 1: Compile the Smart Contract
- Open Remix Ethereum IDE
- Select Solidity compiler version 0.8.x
- Compile `MyToken.sol`

Screenshot:  
![Step 1](screenshots/step1_compile.png)

---

### Step 2: Deploy the Contract
- Open Deploy & Run Transactions
- Environment: Remix VM (Osaka)
- Enter initial token supply
- Click Deploy

Screenshot:  
![Step 2](screenshots/step2_deploy.png)

---

### Step 3: Check Token Balance
- Use `balanceOf` function
- Paste the deployed account address
- Verify token balance

Screenshot:  
![Step 3](screenshots/step3_balanceOf.png)

---

### Step 4: Transfer Tokens
- Use `transfer` function
- Enter recipient address
- Enter token amount
- Execute transaction

Screenshot:  
![Step 4](screenshots/step4_transfer.png)

---

### Step 5: Approve Allowance
- Use `approve` function
- Enter spender address
- Enter approved amount

Screenshot:  
![Step 5](screenshots/step5_approve.png)

---

### Step 6: transferFrom Execution
- Use `transferFrom` function
- Enter from address, to address, and token amount
- Execute transaction successfully

Screenshot:  
![Step 6](screenshots/step6_transferFrom.png)

---

## Outcome

- ERC20 token deployed successfully
- Token balances verified
- Token transfers completed
- Allowance and transferFrom functionality working correctly
- All steps documented with screenshots

---

## Submission Details

- This repository is submitted as part of the **Bonus Task**
- Screenshots are provided as proof of execution
- All required ERC20 operations are completed successfully

---

## Author

**N. Blessy**

