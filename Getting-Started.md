This is an instruction for how to create and publish a transaction by sub-wallet

- [Create a normal transaction](#Create-a-normal-transaction)
- [Create a cross-chain transaction](#Create-a-cross-chain-transaction)
  - [Create a deposit transaction](#Create-a-deposit-transaction)
  - [Create a withdraw transaction](#Create-a-withdraw-transaction)
- [Sign and publish transaction](#Sign-and-publish-transaction)
- [Development](#Development)
- [Demo of details](#Demo-of-details)


## Create a normal transaction

* Create a normal transfer asset transaction implemented in SubWallet

```c++
const std::string fromAddress = "";
const std::string toAddress = "EYMVuGs1FscpgmghSzg243R6PzPiszrgj7";
const std::string amount = "100000000"; // 1 ELA
const std::string memo = "Hello elastos";
bool  useVotedUTXO = true;
try {
    nlohmann::json tx = subWallet->CreateTransaction(
        fromAddress, toAddress, amount, memo, useVotedUTXO);
} catch (...) {
    // exception process
}
```

## Create a cross-chain transaction

#### Create a deposit transaction

* Deposit 1 ELA to ID chain

```c++
// get genesis address of ID chain
std::string lockedAddress;
try {
    IIdChainSubWallet *IDSubWallet = dynamic_cast<IIdChainSubWallet *>(subWallet);
    if (nullptr == IDSubWallet) {
        // subWallet is not instance of IIdChainSubWallet
    }
    lockedAddress = IDSubWallet->GetGenesisAddress();
} catch (...) {
    // exception process
}

// ...
std::string amount = "100000000";//1 ela
std::string idChainAddress = "EYMVuGs1FscpgmghSzg243R6PzPiszrgj7";
std::string memo = "memo";
// ...
try {
	IMainchainSubWallet *mcSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet);
    if (nullptr == mcSubWallet) {
        // subWallet is not instance of IMainchainSubWallet
        // do something
    }
    nlohmann::json tx = mcSubWallet->CreateDepositTransaction("", lockedAddress, amount,
    idChainAddress, memo);
} catch (...) {
    // exception process
}
```
#### Create a withdraw transaction

* Withdraw 1 ELA from ID chain

```c++
// ...
std::string amount = "100000000"//1 ela;
std::string fromAddress = "";
std::string toMainChainAddress = "EYMVuGs1FscpgmghSzg243R6PzPiszrgj7";
std::string memo = "memo";
try {
    ISidechainSubWallet *SideSubWallet = dynamic_cast<ISidechainSubWallet *>(subWallet);
    if (nullptr == SideSubWallet) {
        // subWallet is not instance of ISidechainSubWallet
    }
    nlohmann::json tx = SideSubWallet->CreateWithdrawTransaction(
        fromAddress, amount, toMainChainAddress, memo);
} catch (...) {
    // exception process
}
```

After creating a transaction, then need to sign and publishing transaction

## Sign and publish transaction

A transaction needed to signed before publish

* Sign `tx`

```c++
// ...
try {
    nlohmann::json signedTx = subWallet->SignTransaction(tx, payPassword);
} catch (...) {
    // exception process
}
```

* After signed `tx`, it's time to publish `signedTx` now

```c++
// ...
try {
    nlohmann::json result = subWallet->PublishTransaction(signedTx);
    std::cout << "Published tx result: " << result.dump() << std::endl;
} catch (...) {
    // exception process
}
```

## Development
Patches are welcome. Please submit pull requests against the **dev** branch.


## Demo of details

<https://github.com/elastos/Elastos.ELA.SPV.Cpp/blob/master/Sample/Sample.cpp>