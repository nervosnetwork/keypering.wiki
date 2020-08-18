# Keypering v0.1.0-alpha.0 Release

### [Downloads](https://github.com/nervosnetwork/keypering/releases/tag/0.1.0-alpha.0)

<h2 align="center">Note</h2>

<p align="center">
  👉 <mark>Keypering is still under active development and considered to be a work in progress</mark> 👈
</p>
<p align="center">
  While <a href="https://github.com/nervosnetwork/neuron/releases" target="_blank" rel="noopener noreferer">Neuron</a> is a mature desktop wallet in Nervos CKB ecosystem and is more suitable for users who are not quite familiar with CKB.
</p>

---

Today, we're excited to publish [Keypering](https://nervosnetwork.github.io/keypering/#/), a brand new desktop wallet for Nervos Network CKB internal developers.

## Why Keypering

- ### Light-weight and fast

  Neuron is designed for the majority of CKB users including those who don't quite understand blockchain or other related details. As an amnenity in CKB ecosystem it has a bulk of work on covering technologies under the hood.
  
  Say synchronization, Neuron even has its own CKB Node and Lumos Indexer.

  While Keypering is intended for developers who have experience on CKB and know how to run a node or some other services of CKB. So Keypering is much more light-weight than Neuron(about 65% in size, 62% in memory) by discarding complex functionalities.

  Since Keypering doesn't need to synchronize over and over, it's also much faster to catch up with the latest state than Neuron.

- ### Flexible

  Privacy and safety take the first place in Neuron, which constrain Neuron in interaction with other DApps or systems.

  And Keypering is made for these cases.

    - Keypering provides a Keypering Agency, which conforms to the [Keypering Protocol](https://nervosnetwork.github.io/keypering/#/protocol), to deliver information to DApps, or conduct tasks from DApps. With Keypering, DApps can fetch addresses, lock scripts to generate transactions and request signing on it.

    - Keypering allows external scripts specified by users to sign transactions, which means the difficulty of scripts distribution is drastically reduced. All a developer needs to do is to provide a lock module implementing the [LockScript Interface](https://github.com/nervosnetwork/keyper/blob/master/packages/specs/src/lock.ts#L22)

- ### Developer-friendly

  Neuron is so serious that it has limited accessibilities to its internal functionalities.

  But Keypering is open to developers, internal functions can be invoked via devtools in the main window for debug.


## Tutorials

- [How to Develop a CKB DApp with Keypering (Video, Chinese + English Subtitles)](https://youtu.be/i-gQ0enK5cY)
- [How to Develop a CKB DApp with Keypering (Slides)](https://docs.google.com/presentation/d/1bswEhjSYwZZnUCF4rRL5x5vfOVXO_kDlbjsojsG94w8/edit?usp=sharing)

## Resources

- [Keypering Manual](https://nervosnetwork.github.io/keypering/#/manual) - User Guide of Keypering
- [Keypering Agency Protocol](https://nervosnetwork.github.io/keypering/#/protocol) - DApp Developer Guide of Keypering
- [Keyper](https://github.com/nervosnetwork/keyper) - Lock Script Manager used in Keypering
- [CKB Rich Node](https://github.com/ququzone/ckb-rich-node) - Remote server used in Keypering
- [CKB Indexer](https://github.com/quake/ckb-indexer) - Core Module of CKB Rich Node
- [CKB Explorer](https://explorer.nervos.org)
- [CKB Faucet](https://faucet.nervos.org)
- [Simplest DApp](https://prototype.ckbapp.dev/simplest-dapp) - The simplest DApp to interact with Keypering
- [Lock Scripts](https://github.com/Keith-CY/keyper_lock_scripts) - Basic lock scripts