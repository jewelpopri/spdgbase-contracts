<p align="center">
  <img src="./logo.png.PNG" width="320"/>
</p>

# SPDGBASE – Base Network Expansion Layer

SPDGBASE is a separate token on Base. Ethereum SPDG is a different contract and asset. See the [Ethereum project site](https://spacedoges.com/) for Ethereum SPDG records.

This repository contains the official smart contracts.

---

## Network
Base

---

## Historical allocation documentation

Total Supply: 100,000,000,000 SPDGBASE  
Reserve: 60,000,000,000 (Locked until Aug 21, 2027)  
Historical Presale Allocation: 20,000,000,000  
DEX Liquidity: 5,000,000,000  
Operations & Expansion: 15,000,000,000  

---

## Contracts

Token Contract  
0x8fAace17021f483f20071D43e22a6BecFCA42F9f  

Historical presale contracts on Base

- [V1 · 0xa70743af9a3b5002ae73f0c548c46c2259bbb370](https://basescan.org/address/0xa70743af9a3b5002ae73f0c548c46c2259bbb370)
- [V2 · 0x49fa29242241096686c741efc1863175f3e6b2ee](https://basescan.org/address/0x49fa29242241096686c741efc1863175f3e6b2ee)

Reserve Lock  
60,000,000,000 tokens  

Lock Transaction  
0xee6895546c4c536831ad08c90d0a0406340394f7b60352525a6aef8e6f7cb97c  

Lock Contract  
0x4F0Fd563BE89ec8C3e7D595bf3639128C0a7C33A  

---

## Historical presale activity

Both direct-sale contracts were finalized as of [Base block 74,757,443](https://basescan.org/block/74757443). The V1 and V2 figures below cover those contracts only. The separate GemPad pool follows.

**V1** recorded zero USDC raised and zero tokens sold. A [separate transfer of 5 USDC](https://basescan.org/tx/0x60015e1a2226cb76290bd4dd3422f43f227d84956c2dd01291c57b4252f881a5) did not count as a purchase. [Finalization](https://basescan.org/tx/0x75cf0a7b4cd937d252e00b9aa5b879ab5fc59f308a33eb37d0a199b795db05b2) transferred 5 USDC and 20 billion SPDGBASE out of the contract.

**V2** recorded four purchases from three addresses totaling 38 USDC and allocated 76,000 SPDGBASE.

| Transaction | USDC | SPDGBASE allocated |
|---|---:|---:|
| [Purchase 1](https://basescan.org/tx/0x46712958fe8179db38d3df05a7b26c3994e792d05455f466f07f21d0a2886f9e) | 10 | 20,000 |
| [Purchase 2](https://basescan.org/tx/0x1403e1a151580a8f45a6c26011e02e07ad4530e22176426fc6eac35c5882c1b1) | 8 | 16,000 |
| [Purchase 3](https://basescan.org/tx/0xc7624524663cc24fdd79cdcb7f84e56d25318ad0e81ce3dab096805a548c2a7a) | 9.5 | 19,000 |
| [Purchase 4](https://basescan.org/tx/0xdf6fd618410b5cfd9dd52a6bf00783f181cdc16ca3f551df9fdeef6956dbc7a6) | 10.5 | 21,000 |

[V2 finalization](https://basescan.org/tx/0x4416d5c5d1726012d47705c8cbf5cd24bcadae93f62537636bfa144c86b0c5ad) transferred 38 USDC and 19,999,924,000 unsold SPDGBASE to the treasury. The contract held 76,000 SPDGBASE at the [earlier balance check](https://basescan.org/block/74474934). The project owner describes the purchases as tests. Blockchain records alone cannot establish buyer identity, intent or off-chain refunds.

The [v1.1 litepaper](https://spdgbase.com/SPDGBASE_Litepaper_v1.1.pdf) described a $300,000 soft cap and a $1.5 million hard cap. Both deployed contracts returned a hard cap of 10 million USDC, matching the [V2 page](https://spdgbase.com/presale-v2.html). These limits are separate from amounts received.


### Separate historical GemPad pool

The publicly advertised [GemPad pool on Base](https://basescan.org/address/0x46039e6d8bc7fe2fb1e100531bbf5de7425b71a4) is separate from V1 and V2. Three observed contributions totaled **152.714708 USDC**. After the [pool cancellation transaction](https://basescan.org/tx/0xbbdf303f982b782e5bb20a28cc0372c0d9f69a3b0c2344d45b5bec1b34e15d71), three observed refunds returned the matching amounts to the corresponding contributor addresses.

| USDC | Contribution | Matching refund |
| ---: | --- | --- |
| 50 | [Receipt](https://basescan.org/tx/0x5bf9a107f09da616c86b4b54246df51e46f16be88eb67a058800e487e283e28a) | [Receipt](https://basescan.org/tx/0x765f778116237d2efe0b76feebf8a2064f4076803a8ec35f602c5d054693ccc6) |
| 50.15 | [Receipt](https://basescan.org/tx/0x44d244627abec7a5ccbf6d46b593f45c7a8bd69fa5d83c91b4b2edbc6525a120) | [Receipt](https://basescan.org/tx/0xcbba56e901cba987df5a147961d79786de46e68d6b0c18db336530b853f8d179) |
| 52.564708 | [Receipt](https://basescan.org/tx/0x6cdd128e5b8de90727a2fd691b9517cbcd8b1f4de32742cd8a55d710d870f640) | [Receipt](https://basescan.org/tx/0xe813cd28b9f35c7d59897c09b80f7f2f92879f809615c62ba72598ae4e4dd327) |

These receipts establish the observed GemPad activity only. They do not establish the intent of a participant, a refund of the separate 38 USDC recorded by V2, or any off-chain outcome.
