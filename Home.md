Welcome to the d3 wiki!
# d3 -- Short for Data Drive Dispatch, a framework for server development

d3 provides a framework for server development. It is especially
well suited for those cases where the server employs a pipeline architecture.
There are two core concepts, the machine, and the instruction set. Combined
with a channel sender and receiver, you have all of the parts necessary for
building a server. Strictly speaking, the d3 framework can be used for non-server
projects, anywhere where you have concurrent, cooperative object instances.

## The Instruction Set
The Instruction Set starts with any kind of enum. It becomes an instruction set
when `MachineImpl` is derived.

## The Machine
The machine is an instance of any struct, implementing one or more instruction sets
and connected to the collective. Machines, asynchronously, communicate with each
other via the instruction sets they implement.

## Example
This example shows how easy it is to create an instruction set, create a machine
and send an instruction to that machine.
``` rust
// A trivial instruction set
#[derive(Debug, MachineImpl)]
enum StateTable { Init, Start, Stop }

// A trivial Alice
pub struct Alice {}

// Implement the Machine trait for Alice
impl Machine<StateTable> for Alice {
     fn receive(&self, cmd: StateTable) {
     }
}

// create the Machine from Alice, getting back a machine and Sender<StateTable>.
let (alice, sender) = executor::connect(Alice{});

// send a command to Alice
// Alice's receive method will be invoked, with cmd of StateTable::Init.
sender.send(StateTable::Init).expect("send failed");
```
## Some Historical Perspective
A few months back I decided to learn Go, and then Rust. When it came to learning Rust, I did a quick game, played with web-assembly, and then decided to build a server to find out just how good Rust is for systems programming. Over the past 30 plus years I've worked on server development; newspaper servers, data base servers, email servers, anti-spam servers, meeting servers, etc. Ya, I've done a lot of server development. Each time I've done the "how do we avoid deadlocks" thing, all too many times. In the past, I've had to apply all kinds of `ticks` to squeeze the most out of server performance. Armed with all that knowledge -- I've earned these gray hairs -- this is my humble take on a different, if not better approach to the problems of server development.

What are those problems?

I've already mentioned performance and deadlocks. There's life-cycle stuff. Some of the code being run commercially today, I wrote 30 years or more years ago or longer. Then, there are model changes, which up at the worse times, often with `something` that in order to work has to wrap a bunch of `somethings` that were never intended to be wrapped.

## What I've built
The solution I've come up with is to have all objects communicate with each other, not through direct, calls into an instance, but through a messages queue consisting of a sender and receiver. And while such systems have existed for decades (I've written more than one), this one has a slightly different twist, all of the messages -- or instructions are expressed as enum variants. Those instructions will be sent through a communication channel. Ok, for those familiar with Rust or Go channel, this all sounds familiar. What the framework adds is monitoring of the channels and providing a uniform implementation for a receiver. The result is that the entire system becomes asynchronous.
I've also provided an organization hierarchy for organizing machines. It is based upon a Component/Coordinator/Connector model, and while not the only possible model, it is one I like.

I must say that I'm impressed by both the performance of Rust and the community supporting it. I could not have built what I did over the past two month without the support of the community or without some standout crates, such as Crossbeam, Mio, AtomicRefCell, and SmartDefault. It has enabled me to write this entire framework quickly and without the use of `Unsafe`. Not that `Unsafe` a bad thing, but it allowed me to focus on what I needed to implement rather that trying to figure out the best/fastest/safest way to do something. I'll optimize later, as I feel premature optimization is a young person's problem.

This is still a work in progress. However, it has advanced enough that I'm publishing it.

Let's look at the code necessary to run a server. You'll find that [here](https://github.com/BruceBrown/d3/wiki/Server-Example)