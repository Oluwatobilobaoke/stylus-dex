# StylusSwap - Decentralized Exchange (DEX) on Arbitrum Stylus

A fully functional Automated Market Maker (AMM) DEX implementation built with Rust for Arbitrum Stylus. This project demonstrates a Uniswap V2-style constant product AMM with liquidity pools, swapping, and liquidity provision features.

## Overview

StylusSwap is a decentralized exchange that allows users to:
- Create liquidity pools for token pairs
- Add and remove liquidity from pools
- Swap tokens through pools with configurable fees
- Support both ERC-20 tokens and native ETH

The DEX uses the constant product formula (`x * y = k`) to maintain liquidity and determine exchange rates between tokens.

## Architecture

### Core Components

#### 1. **Pool Structure**
Each pool contains:
- `token0` & `token1`: The pair of tokens in the pool
- `fee`: The swap fee (in basis points, e.g., 1000 = 10%)
- `liquidity`: Total liquidity in the pool
- `balance0` & `balance1`: Current balances of each token
- `positions`: Mapping of liquidity provider positions

#### 2. **Position Structure**
Tracks individual liquidity provider positions:
- `owner`: Address of the liquidity provider
- `liquidity`: Amount of liquidity tokens owned

### Key Features

#### Pool Creation
- Deterministic pool IDs based on token pair and fee
- Prevents duplicate pools with same parameters
- Tokens are automatically sorted for consistency

#### Liquidity Management
- **Adding Liquidity**: 
  - First liquidity provider sets the initial price ratio
  - Subsequent providers must match the current price ratio
  - Minimum liquidity (1000 units) is locked forever to prevent manipulation
  - Returns liquidity tokens representing share of the pool

- **Removing Liquidity**:
  - Burns liquidity tokens
  - Returns proportional share of both tokens
  - Cannot remove more liquidity than owned

#### Token Swapping
- Implements constant product formula (`x * y = k`)
- Charges configurable swap fees (deducted from output)
- Supports slippage protection via minimum output amount
- Emits events for all swaps with fee details

#### ETH Support
- Native ETH support through zero address (`0x0000...`)
- Automatic handling of ETH transfers via `msg.value`
- Refunds excess ETH automatically
- Same interface for ETH and ERC-20 tokens

### Error Handling

The contract includes comprehensive error handling:
- `PoolAlreadyExists`: Pool with same parameters exists
- `PoolDoesNotExist`: Attempting operations on non-existent pool
- `InsufficientLiquidityMinted`: Initial liquidity too low
- `InsufficientAmount`: Swap or liquidity amount too low
- `InsufficientLiquidityOwned`: Attempting to remove more than owned
- `FailedOrInsufficientTokenTransfer`: Token transfer failed
- `TooMuchSlippage`: Output amount below minimum threshold

## Building and Deployment

### Prerequisites

- Rust 1.87.0 (specified in `rust-toolchain.toml`)
- Cargo and cargo-stylus CLI tool
- An Arbitrum Sepolia testnet RPC URL
- A funded wallet with testnet ETH

### Install Dependencies

```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install Stylus CLI tools
cargo install --force cargo-stylus cargo-stylus-check

# Add WASM target
rustup target add wasm32-unknown-unknown
```

### Build the Contract

```bash
# Build for release (optimized WASM)
cargo build --release --target wasm32-unknown-unknown

# Check if contract is valid for Stylus deployment
cargo stylus check

# Export Solidity ABI for interaction
cargo stylus export-abi
```

### Deploy to Arbitrum Stylus

1. Set up your environment variables:
```bash
# Create a .env file with your configuration
RPC_URL=https://sepolia-rollup.arbitrum.io/rpc
PRIV_KEY_PATH=<path-to-your-private-key-file>
```

2. Deploy the contract:
```bash
# Deploy to Arbitrum Sepolia testnet
cargo stylus deploy --private-key-path=$PRIV_KEY_PATH

# Or using a private key directly (not recommended for production)
cargo stylus deploy --private-key 0x<your-private-key>

# Estimate gas before deployment
cargo stylus deploy --private-key-path=$PRIV_KEY_PATH --estimate-gas
```

3. After deployment, you'll receive:
- Contract address
- Deployment transaction hash
- Activation transaction hash

Example deployment output:
```
deployed code at address: 0x15f7fe757a582634e1ed105ea68f07f6cf240b37
deployment tx hash: 0x0724d00cd527d7f79db19256745fb1633e6ef5a59f2307f933da989071a7abe7
contract activated and ready onchain with tx hash: 0xdaea60dc8f7bdf5100669df06115deb959f870bb30ca3251a271b1bc9248aec2
```

## Running Integration Tests

The project includes comprehensive integration tests using Bun and Viem.

### Prerequisites for Testing

1. Install Bun (JavaScript runtime):
```bash
curl -fsSL https://bun.sh/install | bash
```

2. Navigate to the integration test directory:
```bash
cd integration
```

3. Install dependencies:
```bash
bun install
```

4. Configure test environment:
```bash
# Update chain.ts with your RPC URL and contract address
# Set STYLUS_CONTRACT_ADDRESS environment variable
export STYLUS_CONTRACT_ADDRESS=0x15f7fe757a582634e1ed105ea68f07f6cf240b37
```

### Run Tests

```bash
# Run all tests
bun test

# Run a specific test file
bun test index.test.ts

# Run tests with verbose output
bun test --verbose
```

### Test Coverage

The integration tests cover:
1. **Pool Creation**: Verifies pools can be created and duplicates are prevented
2. **Liquidity Operations**: Tests adding and removing liquidity
3. **Token Swapping**: Validates swap functionality with fees
4. **Error Handling**: Ensures proper error messages for invalid operations
5. **ETH Support**: Tests pools with native ETH

### Test Structure

Each test:
- Deploys mock ERC-20 tokens as needed
- Creates pools with specific parameters
- Performs operations (add liquidity, swap, remove liquidity)
- Verifies balances and state changes
- Checks for proper event emissions

## Usage Examples

### Creating a Pool

```typescript
// Create a pool with two ERC-20 tokens and 10% fee (1000 basis points)
await createPool(tokenA, tokenB, 1000);
```

### Adding Liquidity

```typescript
// Add liquidity to a pool
const [poolId] = await stylusSwap.read.getPoolId([tokenA, tokenB, 1000]);
await addLiquidity(
  poolId,
  100_000n,  // amount of token0
  100_000n,  // amount of token1
  0n,        // minimum token0 (slippage protection)
  0n         // minimum token1 (slippage protection)
);
```

### Swapping Tokens

```typescript
// Swap 10 token0 for token1
await swap(
  poolId,
  10n,    // input amount
  9n,     // minimum output amount (accounting for 10% fee)
  true    // zero_for_one (true = selling token0 for token1)
);
```

### Removing Liquidity

```typescript
// Remove liquidity from pool
const userLiquidity = await getPositionLiquidity(poolId);
await removeLiquidity(poolId, userLiquidity);
```

## Mathematical Model

### Constant Product Formula
The DEX uses the constant product AMM formula:
```
x * y = k
```
Where:
- `x` = balance of token0
- `y` = balance of token1
- `k` = constant product

### Price Calculation
When swapping, the output amount is calculated as:
```
output = y - (k / (x + input))
```

### Fee Calculation
Fees are deducted from the output:
```
fees = output * fee_percentage / 10000
final_output = output - fees
```

### Liquidity Token Calculation
- Initial liquidity: `L = sqrt(amount0 * amount1) - MINIMUM_LIQUIDITY`
- Subsequent liquidity: `L = min((amount0 * totalLiquidity) / balance0, (amount1 * totalLiquidity) / balance1)`

## Security Considerations

1. **Minimum Liquidity Lock**: 1000 units of initial liquidity are locked forever to prevent manipulation
2. **Slippage Protection**: All operations support minimum amount parameters
3. **Overflow Protection**: Uses Rust's safe math operations
4. **Reentrancy Protection**: State updates before external calls
5. **Input Validation**: Comprehensive checks on all user inputs

## Gas Optimization

The contract is optimized for gas efficiency:
- Uses `sol_storage!` macro for efficient storage layout
- Implements batch operations where possible
- Minimizes storage reads/writes
- Compiled with aggressive optimization flags (`opt-level = 3`)

## Events

The contract emits events for all major operations:
- `PoolCreated`: When a new pool is created
- `LiquidityMinted`: When liquidity is added
- `LiquidityBurned`: When liquidity is removed
- `Swap`: When a token swap occurs (includes fee details)

## Development

### Running Unit Tests

```bash
# Run Rust unit tests
cargo test

# Run with verbose output
cargo test -- --nocapture
```

### Linting and Formatting

```bash
# Format code
cargo fmt

# Check formatting
cargo fmt --check

# Run clippy for linting
cargo clippy
```

## Code Explanation

### Main Contract Changes from Counter to DEX

The repository has been transformed from a simple counter contract to a full-featured DEX. Key changes include:

1. **Storage Structure**: Replaced simple `uint256 number` with complex mappings for pools and positions
2. **Pool Management**: Added functions to create and manage liquidity pools
3. **Liquidity Operations**: Implemented add/remove liquidity with proper share calculations
4. **Swap Logic**: Built constant product AMM swap functionality with fees
5. **Token Handling**: Support for both ERC-20 tokens and native ETH
6. **Error Handling**: Comprehensive error types for all failure cases

### Key Functions

- `create_pool()`: Creates a new liquidity pool for a token pair
- `add_liquidity()`: Adds tokens to a pool and mints liquidity tokens
- `remove_liquidity()`: Burns liquidity tokens and returns underlying assets
- `swap()`: Exchanges tokens through a pool with fee collection
- `get_pool_id()`: Generates deterministic pool identifiers
- `get_position_id()`: Generates user position identifiers
- `try_transfer_token()`: Handles both ETH and ERC-20 transfers

## License

This project is licensed under MIT OR Apache-2.0

## Contributing

Contributions are welcome! Please ensure:
- All tests pass
- Code is formatted with `cargo fmt`
- No clippy warnings
- Integration tests cover new functionality

## Resources

- [Arbitrum Stylus Documentation](https://docs.arbitrum.io/stylus/stylus-gentle-introduction)
- [Stylus SDK](https://github.com/OffchainLabs/stylus-rust-sdk)
- [Constant Product AMM Theory](https://docs.uniswap.org/contracts/v2/concepts/protocol-overview/how-uniswap-works)
- [Arbitrum Sepolia Faucet](https://faucet.arbitrum.io/)
- [Arbitrum Sepolia Explorer](https://sepolia.arbiscan.io/)
