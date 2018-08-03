# This tutorial is deprecated, a new one will be published shortly.

# Summary

This document allows you to convert Dogecoins to ERC20-compliant Doge tokens on the Ethereum blockchain. This is one part of a process popularly known as the 2-way peg; the other part consists of converting Doge tokens from the Ethereum blockchain to actual Dogecoins.

For this tutorial we will use Dogecoin mainnet and Ethereum ropsten.

# Requirements

You will need:

* [dogecoin-qt](http://www.dogecoin.com) installed (or dogecoind, but not recommended for newbies).

# Sending money from Dogecoin to Ethereum

1.  Start `dogecoin-qt` by double clicking on the Dogecoin icon. 

    If you prefer to use `dogecoind` use the following command:
    ```
    <path_to_dogecoind>/dogecoind -server -rpcuser=<yourUser> -rpcpassword=<yourPassword>
    ```
    
2.  Wait for the Dogecoin blockchain to be up-to-date.

3.  Make sure you have some DOGE to spend.

4.  Send a transaction from dogecoin-qt/dogecoind to the Doge lock address.
    * Doge lock address: `D596YFweJQuHY1BbjazZYmAbt8jJj4CD3E`
    * Minimum amount: 0.01 DOGE (transaction fee not included)
    * If using dogecoind, type the following command into a terminal:
    
    `curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "sendtoaddress", "params": ["D596YFweJQuHY1BbjazZYmAbt8jJj4CD3E", <valueToSend> ] }' -H 'content-type: text/plain;' http://localhost:22555`
    
    You might get an error message telling you that the wallet must be unencrypred first. If that is the case, type the following command into a terminal and then execute the previous command again:
    
     `curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "walletpassphrase", "params": ["<Your passphrase>", <seconds to keep unencrypted> ] }' -H 'content-type: text/plain;' http://localhost:22555`

5.  Get the Dogecoin transaction hash.
    * If using dogecoin-qt, this isn't necessary. You can go straight to step 6.
    * If using dogecoind, you will have obtained this value in the response to the previous command. It is in the `"result"` field. Copy this value into your clipboard.

6.  Go to the transaction's page on a Dogecoin block explorer.
    * If using dogecoin-qt, go to the **Transactions** pane and right click on the transaction you just sent to `D596YFweJQuHY1BbjazZYmAbt8jJj4CD3E`. The last two menu options are Dogecoin block explorers, namely **dogechain.info** and **chain.so** (dogechain.info is recommended).
    * If using dogecoind, look up the transaction hash you obtained in the previous step on [dogechain.info](http://dogechain.info).
    
7.  Get the Dogecoin address that "sent" the DOGE.
      1. Doge tokens will be assigned to the Ethereum address controlled by the private key who signed the Dogecoin transaction. 
      2. In case the Dogecoin transaction has several inputs, we consider "the address that sent the DOGE" the first input address in the transaction. For instance, in [this transaction](https://dogechain.info/tx/a69923c403319b61e1ad0232087d63ca50a12745fcbdc76a459e5586f5a952a2) the first input address is `DQdN145ebvu3v8uXC7XvGYtmYRdGQERnkL` (in the **Inputs** section at the bottom). The first input should spend a [P2PKH](https://bitcoin.org/en/glossary/p2pkh-address) (pay to public key hash), which is the most common output in Dogecoin. A Dogecoin mainnet P2PKH address should start with a D.
      3. Copy the input address.

8.  Get the private key of the address that sent the DOGE.
    * If using dogecoin-qt:
      1. Click the **Help** menu tab and go to **Debug window**.
      2. Go to the **Console** tab on the debug window and type the following commands:
      ```
      > walletpassphrase "Your passphrase" 600
      > dumpprivkey <address that you just copied>
      ```
      The first step can be ommitted if your wallet is unencrypted (not recommended). For further information on dogecoin-qt commands, just type `help [command name]` into the console.
      
      You will get something like this: `QIUgksMfLCR6WgcEgCV7Qf1LFUT4xp1wSq1as2kKYMScqpyEQ75W`.
    
    * If using dogecoind, type the following command into a terminal:
    
    `curl --user <yourUser>:<yourPassword>  --data-binary '{"jsonrpc": "1.0", "id":"curltest", "method": "dumpprivkey", "params": ["<address that you just copied>"] }' -H 'content-type: text/plain;' http://localhost:22555`
    
      Once again, type the wallet unencryption command from step 4 if you get an error message telling you that your wallet is encrypted.

9. Convert the private key to Ethereum format with [https://utils.rsk.co](https://utils.rsk.co/). Use the **From BTC to RSK key** utility. Don't worry about the fact that it says BTC instead of DOGE and RSK instead of Ethereum - the formats happen to be exactly the same between Bitcoin and Dogecoin and between RSK and Ethereum. This will give you both the Ethereum private key and the public address, which you will need for the next step.

10. Go to [this page on the Etherscan token explorer](https://ropsten.etherscan.io/token/0x0973779ff4bdf749ff1ce9c996225bef34b90e74#balances) and make sure the public Ethereum address you obtained in the previous step shows up at the bottom (**Token Holders** section). The **Quantity** value corresponding to this address should be the amount of DOGE you sent in the transaction, assuming you had not previously sent any DOGE to the lock address.