This is an instruction for how to create and publish a transaction by sub-wallet

- [Create a normal transaction](#Create-a-normal-transaction)
- [Create a cross-chain transaction](#Create-a-cross-chain-transaction)
  - [Create a deposit transaction](#Create-a-deposit-transaction)
  - [Create a withdraw transaction](#Create-a-withdraw-transaction)
- [Create register ID transaction](#Create-register-ID-transaction)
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

## Create register ID transaction

* Create register ID transaction by id chain sub-wallet

```c++
// ...
IIDAgent *IDAgent = dynamic_cast<IIDAgent *>(masterWalelt);
if (IDAgent == nullptr) {
	logger->error("[{}] is not instance of IIdAgent", masterWalletID);
	return ;
}

std::string id = IDAgent->DeriveIDAndKeyForPurpose(1, 0);
nlohmann::json payload = nlohmann::json::parse(
	"{\"Id\":\"ij8rfb6A4Ri7c5CRE1nDVdVCUMuUxkk2c6\",\"Contents\":[{\"Path\":\"kyc/person/identityCard\","
	"\"Values\": [ { \"Proof\": \"\\\"signature\\\":\\\"30450220499a5de3f84e7e919c26b6a8543fd24129634c65"
	"ee4d38fe2e3386ec8a5dae57022100b7679de8d181a454e2def8f55de423e9e15bebcde5c58e871d20aa0d91162ff6\\\","
	"\\\"notary\\\":\\\"COOIX\\\"\", \"DataHash\": \"bd117820c4cf30b0ad9ce68fe92b0117ca41ac2b6a49235fabd"
	"793fc3a9413c0\"}]}]}");
		
payload["ID"] = id;
payload["Sign"] = IDAgent->Sign(id, payload.dump(), payPasswd);

nlohmann::json program = IDAgent->GenerateProgram(id, payload.dump(), payPasswd);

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