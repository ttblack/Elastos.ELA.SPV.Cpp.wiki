This is an instruction for creating a wallet and communicating with node.

- [Initialize](#Initialize)
- [Create Master-Wallet](#Create-a-master-wallet)
- [Create Sub-wallet](#Create-a-sub-wallet)
- [Register callback for sub wallet](#Register-callback-for-sub-wallet)
- [Remove callback from sub wallet](#Remove-callback-from-sub-wallet)
- [Create a normal transfer](#Create-a-normal-transfer)
- [Create a cross-chain transaction](#Create-a-cross-chain-transaction)
- [Create Producer transaction](#Create-Producer-transaction)
  - [Register producer](#Create-a-register-producer-transaction)
  - [Update producer](#Create-a-update-producer-transaction)
  - [Cancel producer](#Create-a-cancel-producer-transaction)
  - [Vote to a producer](#Create-a-vote-transaction-to-a-producer)
  - [Retrieve deposit](#Create-a-retrieve-transaction)
- [Sign and publish transaction](#Sign-and-publish-transaction)
- [Deinitialize](#Deinitialize)
- [Demo](#Demo)

## Initialize

Copy all files(Config.cfg, mnemonic_chinese.txt mnemonic_*.txt) from `Data` directory of source code to the `rootPath`, and then create an instance of **MasterWalletManager**

```c++
const std::string rootPath = "./Data";
const std::string dataPath = "";//If empty, data of wallet will store in rootPath
try {
    MasterWalletManager *manager = new MasterWalletManager(rootPath, dataPath);
    if (manager == nullptr) {
        // fail process
    }
} catch (...) {
	// exception process
}
```

Get created **MasterWallet** and **SubWallet** lists

```c++
try {
    std::vector<IMasterWallet *> masterWallets = manager->GetAllMasterWallets();
    if (masterWallets.size() == 0) {
        // see "Create master wallet" below
    } else {
        for (size_t i = 0; i < masterWallets.size(); ++i) {
            std::vector<ISubWallet *> subWallets = masterWallets[i]->GetAllSubWallets();
            // see transaction operation below
        }
    }
} catch (...) {
    // exception process
}
```

## Create a master wallet

If **"manager->GetAllMasterWallets()"** lists are empty, then create one as needed

* Create standard HD master wallet with the mnemonic

```c++
const std::string walletID = "HDWalletID";
const std::string phrasePassword = "";
const std::string payPassword = "Pay_Password~123^456";
const bool singleAddress = false;
const std::string wordCount = 12;
try {
    const std::string mnemonic = manager->GenerateMnemonic("english", wordCount);
    IMasterWallet *masterWallet = manager->CreateMasterWallet(
        walletID, mnemonic, phrasePassword, payPassword, singleAddress);
} catch (...) {
    // exception process
}
```

* Create 3/4 **multi-sign** master wallet with the mnemonic

```c++
// ...
const std::string mnemonic =
		"abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about";
uint32_t requiredSignCount = 3;
time_t timestamp = 0;
nlohmann::json coSigners = nlohmann::json::parse(
		"[\"03FC8B9408A7C5AE6F8109BA97CE5429C1CD1F09C0655E4EC05FC0649754E4FB6C\","
		" \"02848A8F1880408C4186ED31768331BC9296E1B0C3EC7AE6F11E9069B16013A9C5\","
		" \"02775B47CCB0808BA70EA16800385DBA2737FDA090BB0EBAE948DD16FF658CA74D\","
		" \"03E5B45B44BB1E2406C55B7DD84B727FAD608BA7B7C11A9C5FFBFEE60E427BD1DA\"]");

try {
	// ...
    IMasterWallet *masterWallet = manager->CreateMultiSignMasterWallet(
        walletID, mnemonic, phrasePassword, payPassword, coSigners, requiredSignCount, timestamp);
} catch (...) {
    // exception process
}
```

* Create 3/4 **read-only multi-sign** master wallet

```c++
// ...
nlohmann::json coSigners = nlohmann::json::parse(
		"[\"03FC8B9408A7C5AE6F8109BA97CE5429C1CD1F09C0655E4EC05FC0649754E4FB6C\","
		" \"02848A8F1880408C4186ED31768331BC9296E1B0C3EC7AE6F11E9069B16013A9C5\","
		" \"02775B47CCB0808BA70EA16800385DBA2737FDA090BB0EBAE948DD16FF658CA74D\","
		" \"03E5B45B44BB1E2406C55B7DD84B727FAD608BA7B7C11A9C5FFBFEE60E427BD1DA\"]");
uint32_t requiredSignCount = 3;
time_t timestamp = 0;

try {
    // ...
    IMasterWallet *masterWallet = manager->CreateMultiSignMasterWallet(
        walletID, coSigners, requiredSignCount, timestamp);
} catch (...) {
    // exception process
}
```

## Create a sub wallet

* Get all supported sub wallet ID

```c++
// ...
try {
    std::vector<std::string> subWalletIDList = masterWallet->GetSupportedChains();
} catch (...) {
    // exception process
}
```

* Create a sub wallet

```c++
uint64_t feePerKB = 10000;
try {
    ISubWallet *subWallet = masterWallet->CreateSubWallet(subWalletIDList[0], feePerKB);
} catch (...) {
    // exception process
}
```

## Register callback for sub wallet

```c++
class SubWalletCallback: public ISubWalletCallback {
    public:
        ~SubWalletCallback() {}
        SubWalletCallback() {}

        virtual void OnTransactionStatusChanged(
            const std::string &txid,const std::string &status,
            const nlohmann::json &desc,uint32_t confirms) {
            std::cout << "OnTransactionStatusChanged -> " << std::endl;
        }
        virtual void OnBlockSyncStarted() {
            std::cout << "OnBlockSyncStarted" << std::endl;
        }
        virtual void OnBlockHeightIncreased(uint32_t currentBlockHeight,
                                            uint32_t estimatedHeight) {
            std::cout << "OnBlockHeightIncreased -> " << std::endl;
        }
        virtual void OnBlockSyncStopped() {
            std::cout << "OnBlockSyncStopped" << std::endl;
        }
        virtual void OnBalanceChanged(uint64_t balance) {
            std::cout << "OnBalanceChanged -> " << std::endl;
        }
        virtual void OnTxPublished(const std::string &hash,
                                   const nlohmann::json &result) {
		    logger->debug("OnTxPublished -> hash = {}, result = {}",
                          hash, result.dump());
	    }

	    virtual void OnTxDeleted(const std::string &hash, bool notifyUser,
                                 bool recommendRescan) {
		    logger->debug("OnTxDeleted -> hash = {}, notifyUser = {}, recommendRescan",
                          recommendRescan);
	    }
}

try {
    SubWalletCallback *callback = new SubWalletCallback();
    subWallet->AddCallback(callback);
} catch (...) {
    // exception process
}
```

## Remove callback from sub wallet

```c++
// ...
try {
    subWallet->RemoveCallback(callback);
} catch (...) {
    // exception process
}
```
If you create a sub wallet, you can Sync the data from the connected node. we can send and receive ela with this wallet.

Now we can create the transaction and published it now.
## Create a normal transfer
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
## Create Producer transaction

#### Create a register producer transaction
```c++
// ...
std::string pubKey = mainchainSubWallet->GetOwnerPublicKey();
std::string nodePubKey = "0296e28b9bced49e175de2d2ae0e6a03724da9d00241213c988eeb65583a14f0c9";
std::string nickName = "xxx";
std::string url = "xxx.com";
std::string ipAddress = "127.0.0.1:8080";
uint64_t location = 86;
std::string memo = "memo";

try {
    IMainchainSubWallet *mainchainSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet);
    if (mainchainSubWallet == nullptr) {
		//subWallet is not instance of IMainchainSubWallet
		return;
    }
    nlohmann::json payload = mainchainSubWallet->GenerateProducerPayload(pubKey, nodePubKey, nickName, url, ipAddress,
							location, payPasswd);
	
    nlohmann::json tx = mainchainSubWallet->CreateRegisterProducerTransaction("", payload, std::to_string(500000000000 + 10000),memo);
} catch (...) {
    // exception process
}
	
```

#### Create a update producer transaction
```c++
// ...
std::string pubKey = mainchainSubWallet->GetOwnerPublicKey();
std::string nodePubKey = mainchainSubWallet->GetPublicKey();
std::string nickName = "xxx";
std::string url = "xxx.com";
std::string ipAddress = "110.110.110.110";
uint64_t location = 86;
std::string memo = "memo";
try {
    IMainchainSubWallet *mainchainSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet)
    if (mainchainSubWallet == nullptr) {
		//subWallet is not instance of IMainchainSubWallet
       return;
    }
    nlohmann::json payload = mainchainSubWallet->GenerateProducerPayload(pubKey, nodePubKey, nickName, url, ipAddress,
							location, payPasswd);
	
    nlohmann::json tx = mainchainSubWallet->CreateUpdateProducerTransaction("", payload, memo);
} catch (...) {
	// exception process
}

```
#### Create a cancel producer transaction
```c++
// ...
std::string pubKey = mainchainSubWallet->GetOwnerPublicKey();
nlohmann::json payload = mainchainSubWallet->GenerateCancelProducerPayload(pubKey, payPasswd);
std::string memo = "memo";
try {
    IMainchainSubWallet *mainchainSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet);
    if (mainchainSubWallet == nullptr) {
		//subWallet is not instance of IMainchainSubWallet
		return;
    }
    nlohmann::json tx = mainchainSubWallet->CreateCancelProducerTransaction("", payload, memo);
} catch (...) {
	// exception process
}

```

#### Create a vote transaction to a producer
```c++
// ...
nlohmann::json producers = nlohmann::json::parse("[\"0205a250b3a96ccc776604fafb84b0f8623fdfda6ec8f42c9154aa727bd95edfe2\",\"03d55285f06683c9e5c6b5892a688affd046940c7161571611ea3a98330f72459f\",\"032459feb52daadef9d6336386bd962c4ca28077c54bda35c83b9430fc9ce7e049\",\"02b6d98b9e8f484e4ea83d5278099be59f945951bb6dc464b792ba0895eab1a774\",\"02f545384070dbee5e259502bd2c22382082c64505ff9df6bb36e3ba44f0607b7e\"]");
std::string stake = "5000000000";
std::string memo = "memo";

try {
    IMainchainSubWallet *mainchainSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet);
    if (mainchainSubWallet == nullptr) {
		//subWallet is not instance of IMainchainSubWallet
		return;
    }
	
    nlohmann::json tx = mainchainSubWallet->CreateVoteProducerTransaction("", stake, producers, memo, true);
} catch (...) {
    // exception process
}

```
#### Create a retrieve transaction
```c++
// ...
std::string memo = "memo";
std::string stake = "5000000000";
try {
    IMainchainSubWallet *mainchainSubWallet = dynamic_cast<IMainchainSubWallet *>(subWallet);
    if (mainchainSubWallet == nullptr) {
		//subWallet is not instance of IMainchainSubWallet
		return;
    }
    nlohmann::json tx = mainchainSubWallet->CreateRetrieveDepositTransaction(stake, memo);
} catch (...) {
    // exception proces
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
manager->FlushData();
delete manager;
```


## Demo
<https://github.com/elastos/Elastos.ELA.SPV.Cpp/blob/master/Sample/Sample.cpp>