### High Availability 
Copied from [https://github.com/lightningdevkit/rust-lightning/wiki/High-Availability](https://github.com/lightningdevkit/rust-lightning/wiki/High-Availability)  
Dev Random edited this page on 16 Jan 2021  
Initial thoughts about high availability (original author @devrandom).

A highly available installation should have replication at these layers:

Signer - there should be a quorum of signers that have to agree for channel state advancement
Channel Monitor - there should be at least one Monitor replica reacting to on-chain events
Network handler (everything other than Signer/Monitor)
The network handler should probably be in a active+hot-standby configuration, but maybe we can do active+active or partition by channel.

The reason for the Signer to require a quorum (majority) is consistency. If a tx is revoked by a subset, you don't want it to be signed for broadcast by a different subset. The requirement for majority results in a final consensus on each state change.

Signer state changes include: funding, revocation, signing of a holder commitment tx, signing of a counterparty commitment tx, cooperative close, detection of a counterparty broadcast of a commitment tx and completion of a sweep.

The signer layer should have a TEMPFAIL result, which would defer the operation and retry later. For example, there may not be a quorum for one channel due to replica failures, but another channel can go ahead. This requires some additional code to implement the deferral. This failure is different from "internal errors", such as missing key material, hardware error, wrong state, etc., which should alert an operator to a production problem with the replica.

Since the blockchain enforces consistency on reactions to on-chain events (a UTXO can only be spent once), the Monitors don't need to coordinate, but they could to reduce load.

TODO: once this page matures, it should be folded into LDK docs

### From lightning-0.0.112/src/chain/keysinterface.rs

A phantom node payment is a payment made to a phantom invoice, which is an invoice that can be                                                       
paid to one of multiple nodes. This works because we encode the invoice route hints such that
LDK will recognize an incoming payment as destined for a phantom node, and collect the payment
itself without ever needing to forward to this fake node.

Phantom node payments are useful for load balancing between multiple LDK nodes. They also
provide some fault tolerance, because payers will automatically retry paying other provided
nodes in the case that one node goes down.

Note that multi-path payments are not supported in phantom invoices for security reasons.
In the hypothetical case that we did support MPP phantom payments, there would be no way for
nodes to know when the full payment has been received (and the preimage can be released) without
significantly compromising on our safety guarantees. I.e., if we expose the ability for the user
to tell LDK when the preimage can be released, we open ourselves to attacks where the preimage
is released too early.

### PhantomKeysManager
Similar to [`KeysManager`], but allows the node using this struct to receive phantom node
payments.

A phantom node payment is a payment made to a phantom invoice, which is an invoice that can be
paid to one of multiple nodes. This works because we encode the invoice route hints such that
LDK will recognize an incoming payment as destined for a phantom node, and collect the payment
itself without ever needing to forward to this fake node.

Phantom node payments are useful for load balancing between multiple LDK nodes. They also                                                                              
provide some fault tolerance, because payers will automatically retry paying other provided
nodes in the case that one node goes down.

Note that multi-path payments are not supported in phantom invoices for security reasons.
In the hypothetical case that we did support MPP phantom payments, there would be no way for
nodes to know when the full payment has been received (and the preimage can be released) without
significantly compromising on our safety guarantees. I.e., if we expose the ability for the user
to tell LDK when the preimage can be released, we open ourselves to attacks where the preimage
is released too early.

Switching between this struct and [`KeysManager`] will invalidate any previously issued
invoices and attempts to pay previous invoices will fail.
