# Hello Starknet - Balance Management Contract

A simple Cairo smart contract for managing a balance on Starknet, demonstrating basic arithmetic operations (addition and subtraction).

## Overview

This contract implements a basic balance management system with the following features:
- **Increase Balance**: Add a specified amount to the contract balance
- **Decrease Balance**: Subtract a specified amount from the contract balance (with validation)
- **Get Balance**: Retrieve the current contract balance

## Contract Interface

```cairo
#[starknet::interface]
pub trait IHelloStarknet<TContractState> {
    /// Increase contract balance.
    fn increase_balance(ref self: TContractState, amount: felt252);
    /// Decrease contract balance.
    fn decrease_balance(ref self: TContractState, amount: felt252);
    /// Retrieve contract balance.
    fn get_balance(self: @TContractState) -> felt252;
}
```

## Functions

### `increase_balance(amount: felt252)`
Increases the contract balance by the specified amount.

**Parameters:**
- `amount`: The amount to add to the balance (must be non-zero)

**Validations:**
- Amount cannot be 0

**Example:**
```cairo
contract.increase_balance(100);
```

### `decrease_balance(amount: felt252)`
Decreases the contract balance by the specified amount using a subtraction algorithm.

**Parameters:**
- `amount`: The amount to subtract from the balance (must be non-zero)

**Validations:**
- Amount cannot be 0
- Current balance must be greater than or equal to the amount (prevents underflow)

**Example:**
```cairo
contract.decrease_balance(50);
```

### `get_balance() -> felt252`
Returns the current balance stored in the contract.

**Returns:**
- Current contract balance as `felt252`

**Example:**
```cairo
let current_balance = contract.get_balance();
```

## Implementation Details

### Subtraction Algorithm
The `decrease_balance` function implements a safe subtraction algorithm with the following logic:

1. **Validation**: Checks that the amount is not zero
2. **Balance Check**: Reads the current balance and verifies it's sufficient
3. **Subtraction**: Performs the arithmetic operation: `new_balance = current_balance - amount`
4. **Update**: Writes the new balance to storage

```cairo
fn decrease_balance(ref self: ContractState, amount: felt252) {
    assert(amount != 0, 'Amount cannot be 0');
    let current_balance = self.balance.read();
    assert(current_balance >= amount, 'Insufficient balance');
    self.balance.write(current_balance - amount);
}
```

## Storage

The contract uses a single storage variable:
- `balance: felt252` - Stores the current contract balance

## Building and Testing

To build the contract:
```bash
scarb build
```

To run tests:
```bash
scarb test
```

## Usage Example

```cairo
// Increase balance by 100
contract.increase_balance(100);

// Check balance (should be 100)
let balance = contract.get_balance();

// Decrease balance by 30
contract.decrease_balance(30);

// Check balance (should be 70)
let balance = contract.get_balance();
```

## Error Handling

The contract includes proper error handling:
- `'Amount cannot be 0'`: Thrown when trying to increase or decrease by zero
- `'Insufficient balance'`: Thrown when trying to decrease by more than the current balance

## License

This is a demonstration contract for learning purposes.
