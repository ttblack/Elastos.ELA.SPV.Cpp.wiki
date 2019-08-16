This is an instruction for how to create and publish a transaction

## Sub wallet

* Create a normal transfer asset transaction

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
## Main chain sub wallet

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
## Side chain sub wallet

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

## ID chain sub wallet

* Create register ID transaction

```c++
// ...
const nlohmann::json payload = "...";
const nlohmann::json program = "...";
const std::string fromAddress = "...";
try {
    IIdChainSubWallet *IDSubWallet = dynamic_cast<IIdChainSubWallet *>(subWallet);
    if (nullptr == IDSubWallet) {
        // subWallet is not instance of IIdChainSubWallet
    }
    nlohmann::json tx = IDSubWallet->CreateIdTransaction(
        fromAddress, payload, program, memo);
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

* After signed `tx`, it's time to publish `signed tx` now

```c++
// ...
try {
    nlohmann::json result = subWallet->PublishTransaction(signedTx);
    std::cout << "Published tx result: " << result.dump() << std::endl;
} catch (...) {
    // exception process
}
```

## Remove master wallet

Destroy a master wallet created before, and remove local storage

```c++
try {
    manager->DestroyWallet(walletID);
} catch (...) {
    // exception process
}
```

## Deinitialize

Delete instance **MasterWalletManager** before program exit

```c++
delete manager;
```

## Development
Patches are welcome. Please submit pull requests against the **dev** branch.


## More

Learn more about this repository please refer to the following links:
- [interfaces document](https://raindust.github.io/Elastos.ELA.SPV.Cpp.Document/)