## Creating a Device

### `UnitDevice::make` - Creates a `UnitDevice` directly from a path.

```rust
let device = UnitDevice::make("path/to/source.asm")
  .expect("Compilation failed.");
```

### `UnitDevice::binary` - Creates a `Binary` object from a path.

Can be used to configure a binary with the `with_mount` and `with_mount_data` objects. Combine with `UnitDevice::new` to create a `UnitDevice`.

`UnitDevice::make(path)` is equivalent to `UnitDevice::binary(path).map(|bin| UnitDevice::new(bin))`.

```rust
let binary = UnitDevice::binary("path/to/source.asm")
  .expect("Compilation failed.")
  .with_mount(0x10008000, 0x80000); // display
```

### `UnitDevice::new` - Creates a `UnitDevice` from a `Binary`.

You can combine this with `UnitDevice::binary`, or the `titan::assembler::string::assemble_from` or `titan::assembler::string::assemble_from_path` methods to generate binaries.

```rust
let assembly_text = "label: j label";

let binary = titan::assembler::string::assemble_from(assembly_text)
  .expect("Compilation failed.");

let device = UnitDevice::new(binary);
```

## Execution

### `StopConditions`

There are several conditions that can be passed to `execute_until` to configure when to stop executing.

 - `StopCondition::Address(u32)` - Stops execution once the PC hits `address`. Use like `Address(0x1000)`.
 - `MaybeLabel(LabelIdentifier)` - Stops execution once the PC hits this label. If the label doesn't exist, this condition does nothing. Use like `MaybeLabel("fib".into())`.
 - `Label(LabelIdentifier)` - Stops execution once the PC hits this label. If the label doesn't exist, a `UnitDeviceError::MissingLabel` is thrown.
 - `Steps(u32)` - Stops execution after a certain number of instructions are executed (raw instructions, pseudo instructions may count as multiple).
 - `Timeout(Duration)` - Stops execution after the duration passes. You should usually pass this to your execute_until calls to avoid endless running.
 - `Complete` - If passed, execution hitting the end of the program does **not** throw `UnitDeviceError::ProgramCompleted`.

### `UnitDevice::execute_until` - Execute until any condition is met.

```rust
device.execute_until([
  Address(0xEAEAEAEA), // Stops once PC reaches the 0xEAEAEAEA address.
  Label("fib".into()), // Stops at the required fib label
  MaybeLabel(LabelIdentifier { name: "main", offset: 4 }), // Stops at 4 bytes after the optional main label
  Steps(10000), // Stops after 10000 instructions.
  Timeout(Duration::from_secs(2)), // Stops after 2 seconds.
])
```

## Calling Functions

### `UnitDevice::call` - Calls a method.

You can call this method like so `device.call("label", [1, 2], Some(Duration::from_secs(2)))`.
Calling this method like that will do a few things:

 - Jump to `label` in the assembly (this label must exist).
 - Set $ra to `0xEABADDEA`, $ra will be restored after this function returns.
 - Set $a0 to 1 and $a2 to 2. Parameters are passed within the `[...]`.
 - Create a maximum timeout of 2 seconds. Passing `None` as the third parameter will disable the timeout.
 - Begin executing! Once `0xEABADDEA` is hit, call will return with registers intact.

To check the return value of the method, check the $v0 and $v1 registers.

```rust
device.call("label", [1, 2], Some(Duration::from_secs(2)))
  .expect("Label doesn't exist or timeout ran out!");

// Check return value is equal to 10.
assert_eq!(device.get(RegisterName::V0), 10);
```

## Registers

### `UnitDevice::get` - Get a register value.

Pass in a RegisterName to get a register value.

```rust
assert_eq!(device.get(RegisterName::A0), 10); // $a0 must be equal to 10
```

### `UnitDevice::set` - Set a register value.

Pass in a RegisterName to overwrite a register with that value.

```rust
device.set(RegisterName::A0, 12); // $a0 will be set to 12
```

### `UnitDevice::registers` - Get a copy of all register contents.

Returns a `Registers` object. This includes `pc`, `hi`, `lo`. All 32 main registers are in `line`, and can be indexed with their register index.

```
assert_eq!(device.registers().pc, 0x10000); // Asserts PC = 0x10000
assert_eq!(device.registers().line[4], 10); // Asserts $a0 = 10 (since $a0's register index is 4)
```

## Memory

### `UnitDevice::get_data` - Get bytes from memory.

Returns a vector of `count` bytes at `address`.

```rust
// Asserts that the first 4 bytes at 0x10008000 are as expected
assert_eq!(device.get_data(0x10008000, 4), vec![0x12, 0x34, 0x56, 0x78]);
```

### `UnitDevice::set_data` - Set bytes in memory.

Replaces bytes at `address` with the bytes in `data`.

```rust
// Sets the first 4 bytes at 0x10008000 to these values (e.g. [0x10008000] = 0x12, [0x10008001] = 0x34, etc.)
device.set_data(0x10008000, vec![0x12, 0x34, 0x56, 0x78])
```

### `UnitDevice::get_display_data` - Get display bytes.

Returns `u32` pixels for a square bitmap display at address. Takes a few parameters:

 - `line_byte_length` - The width of the display in bytes. For a 64 pixel wide display, pass 64 * 4 = 256.
 - `address` - The start of the display. Usually 0x10008000.
 - `x` - The x offset into the display.
 - `y` - The y offset into the display.
 - `width` - The width of the bitmap.
 - `height` - The height of bitmap.

Pixels are presented top row first, left to right. `x`, `y`, `width` and `height` are for getting subsets of the display. 

```rust
// Gets the 8x8 grid at coordinates 4, 7 on a 64 pixel wide bitmap display located at 0x10008000.
let pixels = device.get_display_data(256, 0x10008000, 4, 7, 8, 8);

assert_eq(pixels[0], 0xffffff); // asserts the top left pixel is white
assert_eq(pixels[7], 0x000000); // asserts the top right pixel is black
assert_eq(pixels[56], 0xff0000); // asserts the bottom left pixel is red
```

## Debugging

### `UnitDevice::step` - Steps forward an instruction.

Shorthand for `execute_until([Steps(1)])`.

```rust
let start = device.registers().pc;

device.step();

// This instruction better not be a jump or branch! We should have moved up 4 bytes.
assert_eq!(start + 4, device.registers().pc);
```

### `UnitDevice::backstep` - Steps backwards an instruction.

`UnitDevice` supports stepping backwards in execution. Backstep will undo the last instruction by:

 - Moving the PC back to its prior location.
 - Reverting any changes to register contents.
 - Undoing any changes to memory.

Any syscalls or other side effects will remain in place.

```
let start = device.registers();

device.step();
device.backstep();

// All registers should be the same.
assert_eq!(start, device.registers());
```

## Snapshots

### `UnitDevice::snapshot` - Save current state.

Returns a `State` object. This method allows you to store a copy of the current state to be restored later.

This allows you to return a `UnitDevice` back to a prior state in order to try other things.

This creates a full copy of the memory, and is fairly expensive.

```rust
let state = device.snapshot(); // save the state!
```

### `UnitDevice::restore` - Restore to a prior state.

Restores the internal device state to a prior `State`, created with `UnitDevice::snapshot`.

```rust
let start = device.registers().pc;

let state = device.snapshot();
device.step();
state.restore(state);

assert_eq!(start, device.regsiters().pc); // We should be back where we started! Even after the step.
```

## Labels

### `UnitDevice::has_label` - Checks for presence of label in binary.

Returns true if the binary contains a label.

```rust
assert!(device.has_label("fib")) // our fib program MUST have a fib label
```

### `UnitDevice::jump_to` - Jumps to a PC address.

Moves the PC over to the provided address.

```rust
device.jump_to(0xFF00FF00);
assert_eq!(device.registers().pc, 0xFF00FF00); // We're here!
```

### `UnitDevice::jump_to_label` - Jumps to a provided label.

```rust
device.jump_to_label("fib")
  .expect("Label does not exist!");

// PC is now pointing at the fib label.
```

### `UnitDevice::label_for` - Gets a label for a provided address.

Returns a label for a provided address, if it exists.

If multiple labels are pointing at the same address, any of them are returned.

```rust
assert_eq!(device.label_for(0x40000), "main".to_string()) // Main should be at the entry PC.
```

### `UnitDevice::arrived_at_label` - Checks if PC has arrived at a label.

Returns true if the PC is currently at a provided label.

```rust
device.jump_to_label("fib");
assert_eq!(device.arrived_at_label("fib")); // We just jumped here!
```

### `UnitDevice::binary::labels` - HashMap of label names to addresses in binary.

Raw binary label information. Contains details for all labels in the binary.

```rust
assert!(device.binary.labels.contains_key("hello"))
```

## Disassembly

### `UnitDevice::instruction_at` - Disassembles the instruction at an address.

Returns an instruction located at the provided `address` in memory. `None` is returned if the instruction is malformed.

```rust
// Check to ensure the entry point has an infinite loop instruction.
assert_eq!(device.instruction_at(0x40000), Instruction::J { address: 0x40000 });
```

### `UnitDevice::addresses_for` - Selector for addresses that match an instruction.

Iterates through all bytes in the Binary. Disassembles the instruction at that memory location and then invokes the matcher. All addresses that have instructions where matchers return true are returned.

```rust
// I need all the addresses of Jump instructions:
let addresses = device.addresses_for(|instruction| match instruction {
  Instruction::J { .. } => true,
  _ => false
});

println!("{:?}", address); // all addresses for J instructions!
```

## Inspecting State and Debugger

### `UnitDevice::executor` - Debugger information.

To access lower level information about state or memory, use `with_state` or `with_memory`.

```rust
device.executor.with_state(|state| {
  assert_eq!(state.registers.pc, 0x40000);
  assert_eq!(state.registers.hi, 0);
})

device.executor.with_memory(|memory| {
  assert_eq!(memory.get_u32(0x10008000), 0xff0000);
  memory.set_u16(0x10008000, 0xfabc);
})
```

## Intercepting Syscalls

All syscalls will throw an exception if not handled by one of these two methods.

Call these methods before executing anything (while you're configuring UnitDevice) to ensure your handler works.

### `UnitDevice::handle_syscall` - Provide handler for a specific $v0 syscall.

Only one handler is allowed for a $v0 at a time, this will replace an older handler.

```rust
device.handle_syscall(10, || { /* this is called when syscall with $v0 = 10 is invoked */ })
```

### `UnitDevice::handle_any_syscall` - Provide a default handler for all syscalls.

Only one default handler for all syscalls is allowed at a time, this will replace all handlers.

The default handler is invoked only if there is now `handle_syscall` handler for this $v0 value.

```rust
device.handle_any_syscall(|| { /* this is called when a syscall is invoked */ })
```
