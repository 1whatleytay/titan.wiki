This page describes how to create a test crate for Titan MIPS.
A test target is a rust crate that checks for expected behaviour for a MIPS assembly file.

To follow along, please install:

 - Rust (https://www.rust-lang.org)
 - An IDE or Text Editor

[CLion](https://www.jetbrains.com/clion/) with the [Rust Plugin](https://www.jetbrains.com/rust/) is an incredible Rust IDE that will provide for most of your needs.
For a free option, [Visual Studio Code](https://code.visualstudio.com) with the Rust plugin will do well.

## Creating a Target

You can create a Rust target with cargo. The following will create a crate with the name `test-fib`. 

```sh
cargo init test-fib
```

You can then enter the `test-fib` directory. There should be two files:

 - `Cargo.toml` - Project configuration file.
 - `src/main.rs` - Main function script.

## Configuring Titan

To add `titan` as a dependency, edit the Cargo.toml file and add the following line under the `[dependencies]` section:

```toml
[dependencies]
titan = { git = "https://github.com/1whatleytay/titan" }
```

Optionally, you can run `cargo update` in the terminal to download titan. This is done automatically when building or running your crate with cargo, but it can help your editor provide suggestions for `titan` components.

## Fibonnaci.asm

We will be testing this fibonacci.asm file. I will save it under /path/to/fibonacci.asm on my system.

```asm
fib:
    subi $sp, $sp, 12
    sw $ra, 0($sp)
    sw $s0, 4($sp)
    sw $s1, 8($sp)
    
    li $v0, 0
    ble $a0, 0, end
    
    li $v0, 1
    ble $a0, 1, end
    
    move $s0, $a0
    
    subi $a0, $s0, 1
    jal fib
    move $s1, $v0
    
    subi $a0, $s0, 2
    jal fib
    
    add $v0, $v0, $s1
    
end:
    lw $ra, 0($sp)
    lw $s0, 4($sp)
    lw $s1, 8($sp)
    addi $sp, $sp, 12
    
    jr $ra
```

## Creating your First Test

Now, open `src/main.rs` in your editor. The primary interface for testing in Titan is `UnitDevice`. We will start by:

 - Creating a `UnitDevice` from our `/path/to/fibonacci.asm` file.
 - Calling the `fib` function in our `fibonacci.asm` file with value 10.
 - Checking to ensure the return value is 55.

Our main.rs will look like this:
```rust
use std::time::Duration;
use titan::unit::device::UnitDevice;
use titan::unit::register::RegisterName;

fn main() {
    // Assemble fibonacci.asm and create a UnitDevice from it.
    let device = UnitDevice::make("/path/to/fibonacci.asm".into())
        .expect("Failed to compile fibonacci.asm.");

    // Once the UnitDevice is created, the program is in a paused state at the entry PC.
    // Use UnitDevice's `execute_until` or `call` methods to start executing the program.
    
    // Call the function at the label `fib` with parameter 10 and a timeout of 2 seconds.
    // This will set $ra to 0xEABADDEA and jump to the label.
    device.call("fib", [10], Some(Duration::from_secs(2)))
        .expect("Failed to complete fib(10), either label is missing from file or timeout completed.");
    
    // Get the $v0 register and ensure its value is 55.
    assert_eq!(device.get(RegisterName::V0), 55);
}
```

Now, run the crate with:

```sh
cargo run
```

If the test succeeded, the crate will exit with code 0.
If the test failed, rust will panic at any of the `assert` or `expect` calls and the process will finish with 101.

## Multiple Tests

`UnitDevice` is pure and works with other unit testing frameworks (like [rust's testing framework](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)).

`UnitDevice` also provides a `test` method that allows you to configure and catch panics for multiple tests.

First, write test methods. All test methods take one `UnitDevice` parameter:

```rust
use std::time::Duration;
use titan::unit::device::{StopCondition, UnitDevice};
use titan::unit::register::RegisterName;

fn test_fib_does_recurse(device: UnitDevice) {
    // Jump to the fib function.
    device.jump_to_label("fib")
        .expect("Missing fib label.");

    // Set first parameter to 5.
    device.set(RegisterName::A0, 5);
    device.set(RegisterName::RA, 0xEABADDEA);

    // Keep executing until we hit the fib label again or we timeout.
    device.execute_until([
        StopCondition::Label("fib".into()),
        StopCondition::Timeout(Duration::from_secs(2))
    ])
        .expect("Timeout has been hit.");

    // Ensure we are currently at the fib label.
    assert_eq!(device.arrived_at_label("fib"));

    // Continue executing until we hit the return address or timeout.
    device.execute_until([
        StopCondition::Address(0xEABADDEA),
        StopCondition::Timeout(Duration::from_secs(2))
    ])
        .expect("Timeout has been hit.");
    
    // Check result, just in case!
    assert_eq!(device.get(RegisterName::V0), 5);
}

fn test_fib_saved_registers(device: UnitDevice) {
    let saved = device.registers().saved();
    
    // Call the fib function.
    device.call("fib", [14], Some(Duration::from_secs(2)))
        .expect("Timeout hit.");
    
    // Ensure all saved registers are preserved.
    assert_eq!(device.registers().saved(), saved);
}
```

We can now use the `UnitDevice::test` method to run these two tests. The `test` method takes two parameters:

 - A closure that creates a `UnitDevice` for each test.
 - A slice of all test methods to run.

We can invoke it like such:

```rust
fn main() {
    UnitDevice::test(|| {
        // This UnitDevice will be automatically created and passed to each test.
        UnitDevice::make("/path/to/fibonacci.asm".into())
            .expect("Failed to compile.")
    }, &[
        test_fib_does_recurse,
        test_fib_saved_registers
    ])
        .expect("One of the tests failed!")
}
```

## Display, Keyboards and Syscalls

We can configure our UnitDevice to mount memory for our keyboard and display regions.

The keyboard is at `0xFFFF0000` (~0x100 bytes) and the display is at `0x10008000` (~0x80000 bytes).

We can mount memory in a `UnitDevice` using the `mount_data` method:

```rust
UnitDevice::test(|| {
    let mut device = UnitDevice::make("/path/to/fibonacci.asm".into())
        .expect("Failed to compile.");

    // Mount a display (initialized to 0s).
    device.mount_data(0x10008000, vec![0; 0x80000]);

    device
}, &[test_display_was_written])
    .expect("One of the tests failed!")
```

You can also use `Binary` to configure a UnitDevice. The advantage main advantages of using binaries is that:

 - The assembler is only invoked once to build the Binary for multiple tests.
 - You can configure memory regions in the binary before creating a UnitDevice (like a display or keyboard).

To build the binary yourself and mount regions for your keyboard and display into the binary:

```rust
// Use the `binary` method on UnitDevice to build a binary.
let binary = UnitDevice::binary("/path/to/fibonacci.asm".into())
    .expect("Failed to compile")
    .with_mount_display()
    .with_mount_keyboard();

UnitDevice::test(|| {
    // Use the `new` method to create a UnitDevice from a binary.
    UnitDevice::new(binary)
}, &[test_display, test_keyboard])
    .expect("One of the tests failed!")
```

Assembly programs will often invoke syscalls. `UnitDevice` does not provide default handling for syscalls, and will throw an exception if called.

To provide handling for a specific syscall (ex. $v0 = 11), use the `handle_syscall` UnitDevice method:

```rust
let mut device = UnitDevice::make("/path/to/fibonacci.asm".into())
    .expect("Failed to compile.");

device.handle_syscall(11, || {
    // This closure will be called when syscall $v0 = 11 is invoked. We will respond by setting $a0 = 10.
    device.set(RegisterName::A0, 10);
})
```

To provide default handling for all syscalls, use the `handle_any_syscall` method. This method will only be invoked if no `handle_syscall` methods cover the current $v0 value.

```rust
let mut device = UnitDevice::make("/path/to/fibonacci.asm".into())
    .expect("Failed to compile.");

device.handle_any_syscall(|| {
    // Get out of there!
    device.jump_to(0x40000)
})
```