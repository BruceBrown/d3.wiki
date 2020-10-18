This is just a simple server, it has a config and runs a single service: Alice. So, what do we need to do get a minimal server up and running?
Here's main, where the settings are read from a config. Followed by setting up logging, and finally displaying the settings.
```rust
fn main() {
    // process the configuration file.
    let settings = settings::Settings::new().expect("configuration error");
    // initialize the logger
    let level_filter = <log::LevelFilter as FromStr>::from_str(&settings.log_level).unwrap();
    CombinedLogger::init(vec![TermLogger::new(
        level_filter,
        Config::default(),
        TerminalMode::Mixed,
    )])
    .unwrap();
    // ensure we have a log of the settings
    log::warn!("{:?}", settings);
```
That takes care of the prologue. Now, the following code start the server and network
```rust
    // start the server and network
    executor::start_server();
    network::start_network();
```
Next, we need to get Alice sorted out...
```rust
    // this should be enough to get Alice up and running
    let _res = alice::configure(settings, &[]);
```
So, we don't want to end immediately, as you'd not be able to interact with Alice.
``` rust
    // sleep for a while, meanwhile go play with Alice.
    let duration = std::time::Duration::from_secs(settings.test_server_duration * 60);
    std::thread::sleep(duration);
```
and finally, when we wake up, shutdown the network and server
```rust
    // finally, shut down the network and server
    network::stop_network();
    executor::stop_server();
}
```
That's it. Well, we still have to talk about Alice, let's start [here](https://github.com/BruceBrown/d3/wiki/Alice-handles-the-web-traffic)