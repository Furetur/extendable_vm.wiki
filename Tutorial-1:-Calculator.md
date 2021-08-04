# About the tutorial

This section describes how to write basic instructions that manipulate the operand stack and get values from the constant pool

We will write a calculator VM that
* can perform addition
* can increment integers
* can fetch any integer from the constant pool

# Type parameters `Constant` and `Value`

The VM state is represented by a `Machine<Constant, Value>` struct, where `Constant` is the type of constants in the constant pool and `Value` is the type of operands.

Our VM will perform operations on integers which it will store on the stack, so the `Value` (type of operands) type parameter will be equal to `i32`. The values in the constant pool also will be integers, so `Constant` type parameter will be `i32`. 

The full type of our machine will be `Machine<i32, i32>`.

# Implementing raw instructions

We will implement 3 instructions: `INC`, `ADD` and `CONSTANT`.
For each instruction we have to write a function that implements its logic and then describe the instruction with a struct.

## `INC` instruction

This instruction increments the integer by popping it from the stack and pushing back the incremented value.

```rust
const INC_INSTRUCTION: Instruction<i32, i32> = Instruction {
    op_code: 0, // unique instruction ID
    name: "INC",
    instruction_fn: InstructionFn::Raw {
        byte_arity: 0, // this instruction accepts 0 arguments
        instruction_fn: inc_instruction
    }
};

fn inc_instruction(
    machine: &mut Machine<i32, i32>,
    _args_ip: InstructionPointer
) -> Result<(), Exception> {
    // pop value from stack
    let value = machine.pop_operand()?;
    println!("Incrementing {}", value);
    // push the incremented value onto stack
    machine.push_operand(value + 1);
    Ok(()) // the instruction finished without exceptions
}
```

## `ADD` instruction

This instruction performs addition by popping 2 operands from the stack and pushing the sum onto the stack.

```rust
const ADD_INSTRUCTION: Instruction<i32, i32> = Instruction {
    op_code: 1,
    name: "ADD",
    instruction_fn: InstructionFn::Raw {
        byte_arity: 0, // this instruction does not have any arguments
        instruction_fn: add_instruction
    }
};

fn add_instruction(
    machine: &mut Machine<i32, i32>,
    _args_ip: InstructionPointer,
) -> Result<(), Exception> {
    // pop both operands from the stack
    let right = machine.pop_operand()?;
    let left = machine.pop_operand()?;
    println!("Adding {} + {}", left, right);
    // push the result
    machine.push_operand(left + right);
    Ok(())
}
```

## `CONSTANT` instruction

This instruction fetches a constant from the constant pool and pushes it onto stack.

For example, if constant pool is `[1, 5, 3]` then `CONSTANT @0` will push `1` onto the stack. `CONSTANT @1` will push `5`.
We can see that this instruction, unlike other instructions, accepts an argument -- the index of the constant that is to be fetched.

```rust
const CONSTANT_INSTRUCTION: Instruction<i32, i32> = Instruction {
    op_code: 2,
    name: "CONSTANT",
    instruction_fn: InstructionFn::Raw {
        // this instruction accepts 1 1-byte argument -- the index of the constant
        byte_arity: 1,
        instruction_fn: constant_instruction
    }
};

fn constant_instruction(
    machine: &mut Machine<i32, i32>,
    mut args_ip: InstructionPointer
) -> Result<(), Exception> {
    // read index of constant in the constant pool
    let constant_index = usize::from(machine.read(&mut args_ip).unwrap());
    // get constant from bytecode chunk
    let constant = machine.code.get_constant(args_ip.chunk_id, constant_index)?;
    println!("Retrieving constant {}", constant);
    // push constant onto stack
    machine.push_operand(*constant);
    Ok(())
}
```

## Building and running the machine

Now we have to create an array of all our instructions and run the VM. Of course, our VM has to execute some code so I've written a small piece of bytecode for it.

```rust
const INSTRUCTIONS: [&Instruction<i32, i32>; 3] = [
    &ADD_INSTRUCTION,
    &CONSTANT_INSTRUCTION,
    &INC_INSTRUCTION
];

fn main() {
    // build the instructions table
    let instructions_table = InstructionTable::instructions(&INSTRUCTIONS);
    // code that will be executed
    let code = Code {
        chunks: vec![Chunk {
            constants: vec![
                1, // @0
                2  // @1
            ],
            code: vec![
                2, 0, // CONSTANT @0
                2, 1, // CONSTANT @1
                1,    // ADD
                0     // INC
            ]
        }]
    };
    // initialize the machine
    let mut machine = Machine::new(&code, instructions_table);
    // push the first call frame
    machine.push_frame(0, "main".to_string(), 0);
    // start the machine
    machine.start();
    // print the value on top of the stack
    println!("{}", machine.pop_operand().unwrap());
}
```

# Using operators to simplify writing instructions

## `INC` instruction as an unary operator

We can look at `INC` as an unary operator `x -> x + 1`. Unary operators can be implemented easily with `InstructionFn::UnaryOp` because the library handles stack manipulations for you.

```rust
const INC_INSTRUCTION: Instruction<i32, i32> = Instruction {
    op_code: 0, // unique instruction ID
    name: "INC",
    instruction_fn: InstructionFn::UnaryOp(inc_operator)
};

fn inc_operator(value: i32) -> Result<i32, Exception> {
    println!("Incrementing {}", value);
    Ok(value + 1)
}
```

## `ADD` instruction as a binary operator

Similarly, `ADD` instruction can be viewed as a binary operator: `(left, right) -> left + right`.

```rust
const ADD_INSTRUCTION: Instruction<i32, i32> = Instruction {
    op_code: 1,
    name: "ADD",
    instruction_fn: InstructionFn::BinaryOp(add_operator)
};

fn add_operator(left: i32, right: i32) -> Result<i32, Exception> {
    Ok(left + right)
}
```
