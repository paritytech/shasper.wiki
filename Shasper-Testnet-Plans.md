Shasper is a Serenity/Ethereum 2.0 phrase 0 full node implementation by Parity Technologies, built on top of the Substrate blockchain framework. To facilitate development and test our various aspects of our implementation, we create short-lived public testnets every week. The testnets are extremely short-lived, usually lasting only a few days. They will have their own validator setups, meaning it's usually not possible for you to author blocks. However, you can connect to the network while it's live, and watch blocks being authored and imported.

### Testnet v1, 24.02.2019

Testnet v1 is mostly block import speed improvements. We are still only testing a subset of beacon chain implementation and the Casper FFG parameters haven't changed.

See [here](https://that.world/~source/shasper/) for current testnet status.

To connect to this network, first build Shasper. Then run:

```
./shasper --chain short-lived --bootnodes /ip4/35.234.98.202/tcp/30333/p2p/QmYxfAN94xhrPFQKstpxGdJWNtn9ap9vVbJP6RzBv5k4Qr
```

### Testnet v0, 15.02.2019

For testnet v0, we test the Casper FFG consensus, including block authoring, justification and finalization. Note that this is a subset of Serenity phrase 0. Many functionalities like committee, RANDAO, eth1 deposit, etc are either disabled or not implemented.

* Casper FFG only with fixed validator set of 2.
* Epoch length is 4, and minimal attestation inclusion delay is removed.

See [here](https://that.world/~source/shasper/) for current testnet status.

To connect to this network, first build Shasper. Then run:

```
./shasper --chain short-lived --bootnodes /ip4/35.234.98.202/tcp/30333/p2p/QmYxfAN94xhrPFQKstpxGdJWNtn9ap9vVbJP6RzBv5k4Qr
```