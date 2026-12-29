# GNUS.ai™ Official Repository

<div align="left">

<!-- GNUS.ai™ logo + title on the same line -->
<img src="https://raw.githubusercontent.com/GeniusVentures/GeniusNetwork/main/gnus-ai-logo.png" width="64" alt="GNUS.ai™" style="vertical-align:left; margin-right: 20px;">
<strong style="font-size: 2.2em; vertical-align:middle;">GNUS.ai™</strong>
<span style="font-size: 1.4em; vertical-align:middle;"> – Decentralized Privacy-First Operating System & Gaming SDK</span>

<br>
<!-- Full-width Genius Ventures, Inc. banner/logo underneath -->
<img src="https://raw.githubusercontent.com/GeniusVentures/GeniusNetwork/main/gvi-logo-only.png" width="56" alt="Genius Ventures, Inc." style="vertical-align:left; margin-right: 20px; max-width: 80px;">
<strong>by Genius Ventures™, Inc.</strong>
<br><br>
</div>

Downloadable computer software (International Class 9) providing the complete GNUS.ai™ operating system and development kit for the Genius Tokens blockchain ecosystem.

GNUS.ai™ is also provided as an online non-downloadable platform (SaaS) for blockchain-integrated gaming and privacy-first computing (International Class 042).

**Trademarks**  
GNUS.ai™ and the GNUS.ai logo are trademarks of Genius Ventures, Inc.  
Genius Ventures™ and the Genius Ventures logo are a trademark of Genius Ventures, Inc.

### Download the complete GNUS.ai™ software now

- **Git clone the full system**  
  ```bash
  git clone --recurse-submodules git@github.com:GeniusVentures/GeniusNetwork.git
  ```

This is the parent repo of all the code for Genius and SuperGenius Token system.

Requirements:
- Python3 (3.7+)
- pip install tqdm
- pip install aiohttp

### Ubuntu and WSL (Ubuntu)

Before running CMake for GeniusCognitiveSystem, GeniusSDK, or SuperGenius, install the Linux keyring development headers. On WSL, run these commands in the Ubuntu shell.

```bash
sudo apt update
sudo apt install -y libsecret-1-dev
```

The Linux secure storage code uses libsecret in addition to the OpenSSL libraries supplied by ThirdParty.

### ThirdParty setup

This is done on a case-sensitive system (OSX)

-Todo:
  add script to install requirements instead of manually installing them
```
 cd thirdparty
 python ../util/install_from_github.py config.txt
```

