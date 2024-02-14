# Multi-signature account (Multisig)

## What is a multisig contract?

A Multisig (multiple-signature) contract is a smart contract that requires multiple valid signatures to execute actions. <br>

Multisigs behave similarly to implicit accounts, except that they implement an M-of-N requirement. 

M of N (where 1 ≤ M ≤ N) represents the threshold of the wallet, with M being the required number of signatures or keys to execute actions and N being the total number of signatures or keys involved. 
For instance, a 3 out of 5 multisig requires three out of five possible valid signatures. This means the funds are still retrievable even if two signatures are lost. It also means that the majority of key-holders must agree and sign in order for the contract to execute actions.

All multisig accounts use the same contract code which you can find [here](https://github.com/SamREye/tezos-multisig-managed-onchain/blob/main/contracts/multisig_managed_state.arl).

Multisigs divide responsibility for contract execution and key management between multiple authorized parties. They are also useful for avoiding single points of failure (loss of a single private key) for contracts holding substantial amounts of tez or other tokens.

## Glossary
1. Proposer - a person who is:
   - listed as one of proposers in the Multisig,
   - proposing a new transaction to be performed.
2. Approver* - a person who is:
   - listed as one of proposers in the Multisig,
   - can approve proposals.
3. Threshold - how many approvals should a proposal get before it can be executed. It's always <= amount of approvers.
4. Pending operations - proposed operations which are waiting either to be approved/executed depending on how many approvals it's gotten at the moment.
5. Approval - a contract call which increases the amount of approvals for a pending operation.
6. Execute - a contract call which executes a pending operation (it's disabled until the operation gets enough approvals).
7. Contract Fee Payer** - a person who pays the fee for the Multisig contract origination. Can, but doesn't have to be one of the approvers.

(*) all approvers are also proposers

(**) all the fees, except for the Multisig contract origination, are paid by the approvers/proposers

## Example workflow

1. A proposer proposes a transaction to be performed on behalf of the Multisig.
2. Approvers now can approve the transaction.
2. Once M (threshold) out of N (total amount of approvers) approve the transaction it can be run.
3. Any of the approvers now can execute the transaction. 

The multisig contract currently used in Umami allows the following actions:
- Receiving tez and tokens (FA1.2 and FA2).
- Transfer tez and tokens (FA1.2 and FA2) owned by the contract.
- Delegate the tez balance owned by the contract.

You can also execute the operations listed above in a **batch**.

**<ins>Note</ins>:** Receiving tez and tokens does not require the agreement of the multisig approvers, anybody can send assets to the contract.

## How to create a Multisig?
- Click the "Create new multisig" button on the accounts page and follow the instructions.
- Once the contract has been originated, all approvers will see a new Multisig account on their accounts page. It is loaded automatically. 

**<ins>Note</ins>:** Please make sure to fill it in correctly because you cannot remove a Multisig. Right now, Umami doesn't support any amendments to the **threshold** or the **approvers list** either.

## How to propose an operation?
- Like with any other implicit operation, just select the Multisig account as the sender. 
- Once you're done, you'll see the proposed operation on the pending operations tab in the Multisig drawer.

You can also approve/execute operations (depending on their status) from the Multisig drawer.
<details>
  <summary>Screenshot of Multisig drawer with pending operations</summary>
<img width="1030" alt="Screenshot 2024-01-31 at 14 14 30" src="https://github.com/trilitech/umami-v2/assets/129749432/df79a498-5fc9-476a-8d24-7b256d73cd25">
</details>

## Current limitations
As of now, Umami:
- Doesn't support having non-implicit accounts as approvers.
- Doesn't have a way to amend the threshold and the approvers.
- Doesn't let you remove a Multisig from the list of accounts (or better said hide, because you cannot remove a contract from the blockchain).
