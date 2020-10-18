Alice is always in a state, so let's define them.
```rust
#[derive(Debug, Copy, Clone, Eq, PartialEq, SmartDefault)]
enum AliceState {
    #[default]
    SendForm,
    Init,
    Start,
    Stop,
    Bye,
}
```
Then we have Alice, in all her glory.
```rust 
#[derive(Debug)]
struct Alice {
    net_sender: NetSender,
    conn_id: NetConnId,
    state: AtomicCell<AliceState>,
}
```
So, Alice has to implement the NetCmd instruction set, there's not much she has to deal with.
```rust
impl Machine<NetCmd> for Alice {
    fn receive(&self, cmd: NetCmd) {
        if let NetCmd::RecvBytes(_, bytes) = cmd {
            self.parse(bytes);
        }
    }
}
```
What remains is parsing the bytes and sending a response. We're not going to go over that. Instead,
this is the function that we'll eventually call to send the response
```rust
impl Alice {
...
    fn send_network_bytes(&self, bytes: Vec<u8>) {
        if self.net_sender.send(NetCmd::SendBytes(self.conn_id, bytes)).is_err() {
            log::warn!("failed to send response");
        }
    }
}
```