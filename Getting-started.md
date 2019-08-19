This is an instruction for creating a wallet and communicating with node.

- [Initialize](#Initialize)
- [Create Master-Wallet](#Create-a-master-wallet)
- [Create Sub-wallet](#Create-a-sub-wallet)
- [Register callback for sub walle](#Register-callback-for-sub-wallet)
- [Remove callback from sub wallet](#Remove-callback-from-sub-wallet)
- [Deinitialize](#Deinitialize)
- [Demo of details](#Demo-of-details)

## Initialize

Copy all files(Config.cfg, mnemonic_chinese.txt mnemonic_*.txt) from `Data` directory of source code to the `rootPath`, and then create an instance of **MasterWalletManager**

```c++
const std::string rootPath = "./Data";
try {
    MasterWalletManager *manager = new MasterWalletManager(rootPath);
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
try {
    const std::string mnemonic = manager->GenerateMnemonic("english");
    IMasterWallet *masterWallet = manager->CreateMasterWallet(
        walletID, mnemonic, phrasePassword, payPassword, singleAddress);
} catch (...) {
    // exception process
}
```

* Create 3/4 **multi-sign** master wallet with the mnemonic

```c++
// ...
const nlohmann::json coSigners = nlohmann::json::parse(
		"[\"xpub6DSDG7HScbZ3v28yA5KR4oe9k9Lf88wPhnqrPmm1a1F5d3Vzb2Q3bBnbjzjjN13FSfmq6aw7UJaE2kV7nD29BEtcscPEcW2cg9GJQGUkv8B\","
		" \"xpub6DCX6mg4DPyx3HVVW1PfvAiFkgsD2DnjKM7Fh9JWBSEzcZYyQb6WqjFeB2QufWtinigaSwki3BaosWxiL6n4gLNQLY99BxPinN9GLskSZ3x\","
		" \"xpub6CmwewNCWuW4pgGLmuYK8DJ5vVB8b7sEdHckKR1JoYZCKe9F1wQHCUxF6pK6TQpPChNy8P8Pzr6DZ6PE8KW1HjH9rNJhDFaGrt4j8EXTW12\","
		" \"xpub6D21tfS6asgKsGBizVCsQrNahi4CgvGm45wMRtqFp3ivEvAnmiDC5KB4q7NPiX47t1pypvJxSmXsSNzBNwWiJTTPReZ6294KU4P867zpY83\"]");
uint32_t requiredSignCount = 3;

try {
	// ...
    IMasterWallet *masterWallet = manager->CreateMultiSignMasterWallet(
        walletID, mnemonic, phrasePassword, payPassword, coSigners, requiredSignCount);
} catch (...) {
    // exception process
}
```

* Create 3/4 **read-only multi-sign** master wallet

```c++
// ...
nlohmann::json coSigners = nlohmann::json::parse(
		"[\"xpub6DSDG7HScbZ3v28yA5KR4oe9k9Lf88wPhnqrPmm1a1F5d3Vzb2Q3bBnbjzjjN13FSfmq6aw7UJaE2kV7nD29BEtcscPEcW2cg9GJQGUkv8B\","
		" \"xpub6DCX6mg4DPyx3HVVW1PfvAiFkgsD2DnjKM7Fh9JWBSEzcZYyQb6WqjFeB2QufWtinigaSwki3BaosWxiL6n4gLNQLY99BxPinN9GLskSZ3x\","
		" \"xpub6CmwewNCWuW4pgGLmuYK8DJ5vVB8b7sEdHckKR1JoYZCKe9F1wQHCUxF6pK6TQpPChNy8P8Pzr6DZ6PE8KW1HjH9rNJhDFaGrt4j8EXTW12\","
		" \"xpub6D21tfS6asgKsGBizVCsQrNahi4CgvGm45wMRtqFp3ivEvAnmiDC5KB4q7NPiX47t1pypvJxSmXsSNzBNwWiJTTPReZ6294KU4P867zpY83\"]");
uint32_t requiredSignCount = 3;

try {
    // ...
    IMasterWallet *masterWallet = manager->CreateMultiSignMasterWallet(
        walletID, coSigners, requiredSignCount);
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


## Demo of details
<https://github.com/elastos/Elastos.ELA.SPV.Cpp/blob/master/Sample/Sample.cpp>