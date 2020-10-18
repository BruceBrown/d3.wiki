Here's Alice. As we saw, the server didn't do much to get Alice up and running, so you might image there's a lot in Alice. Let's look...
```rust
// Alice's coordinator is pretty simple.
#[derive(Debug)]
struct AliceCoordinator {
    // A net_sender is injected, simplifying communincation with the network.
    net_sender: NetSender,
    // The bind_addr is also injected
    bind_addr: String,
}
```
The only thing the coordinator needs to do is create Alice when there's a connection.
```rust
impl AliceCoordinator {
    fn add_connection(&self, conn_id: NetConnId) {
        // create an instance of Alice
        let alice = Alice::new(conn_id, self.net_sender.clone());
        // turn her into a machine in the collective.
        let (_, sender) = executor::connect::<_, NetCmd>(alice);
        // finally, tell the network to send traffic to Alice
        self.net_sender
            .send(NetCmd::BindConn(conn_id, sender))
            .expect("failed to send BindConn");
    }
}
```
The coordinator talks to the network, so it must implement the NetCmd instruction set.
```rust
impl Machine<NetCmd> for AliceCoordinator {
    fn receive(&self, cmd: NetCmd) {
        // handle a new connection event
        if let NetCmd::NewConn(conn_id, _, _, _) = cmd {
            self.add_connection(conn_id);
        }
    }
}
```
Ok, that was too easy. There must be more and there is. The coordinator must implement the ComponentCmd instruction set. However, there's not much to to do there.
```rust
impl Machine<ComponentCmd> for AliceCoordinator {
    fn receive(&self, _cmd: ComponentCmd) {}
}
```
That's it, we're done with the AliceCoordinator. Well, not quite. There is the configure function that needs to be implemented. We'll ignore the crawling through the settings, and focus on the core functionality
```rust
pub fn configure(
    settings: &Settings,
    _components: &[ComponentInfo],
) -> Result<Option<ComponentSender>, ComponentError> {
...
    let coordinator = AliceCoordinator {
                         net_sender: get_network_sender(),
                         bind_addr: tcp_address.to_string(),
                      };
    // Alice's coordinator has to implement 2 instruction sets
    let (m, sender) = executor::connect::<_, NetCmd>(coordinator);
    // tell the network the address and port we want to handle connections for
    get_network_sender()
        .send(NetCmd::BindListener(tcp_address.to_string(), sender))
        .expect("BindListener failed");
    // now for the 2nd instruction set, which is returned
    let sender = executor::and_connect::<_, ComponentCmd>(&m);
    Ok(Some(sender))
}
```
That's it for the coordinator, but what about Alice? Now we're ready to implement [Alice](https://github.com/BruceBrown/d3/wiki/Alice-handles-the-web-traffic).