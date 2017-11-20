The Smart Wallet is core to what allows this concept to work. This is because funds are not actually sent between addresses until the entire Chain Line transaction is complete. They are instead marked as "reserved" and are refundable if certain conditions are met. This opens up possibilities to do things with smart contracts that we otherwise would not be able to do.

Through custom verification scripts that interact with the central "hub" contract, permission to make any withdrawal of funds is either granted or denied, depending on the state of the funds. If there are actively reserved funds held on the account and the withdrawal amount exceeds the available balance ("effective balance") the request is rejected and the transaction cannot proceed.

Unfortunately Chain Line wallet WIF keys cannot be used in Neon or other Neo wallets, but NEO (and other asset) transactions would work as normal, given that the client supports it.

Chain Line users must use the Smart Wallet as the main contract requires this capability to hold reserved funds in order to work.

The main features of the wallet are as follows:

* GAS transactions work like any other wallet. The mechanism of reserved funds is entirely hidden from the user - they don't have to know the details of how it works.

* The Hub "validates" the user wallets as they interact ("invoke") the contract. It does this by building the expected copy of the script, hashing it, and comparing that hash with the script hash of the caller.

* The above combined with a "witness check" ensures that the user is using a wallet with a capability to reserve funds in it. This allows them to use the Chain Line Hub contract.

* The script is created dynamically in the Chain Line client when a user creates a wallet.

