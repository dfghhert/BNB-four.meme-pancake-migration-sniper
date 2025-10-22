# Migration Sniper

A BSC token sniper that monitors for new token pairs and executes quick swaps via PancakeSwap.

## Features

- Monitors PancakeSwap Factory for new WBNB pairs
- Targets tokens ending in "4444"
- Multi-RPC broadcasting for faster transaction propagation
- Real-time event monitoring via WebSocket
- Automatic swap execution with competitive gas pricing

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file with required variables:
```
PRIVATE_KEY=your_wallet_private_key
SNIPER_CONTRACT_ADDRESS=your_deployed_contract_address
WS_PROVIDER_URL=your_websocket_provider_url
```

3. Deploy the sniper contract first and set the address in `.env`

4. Run the sniper:
```bash
npm start
```

## Configuration

- **Target Filter**: Currently set to tokens ending in "4444"
- **Swap Amount**: 0.0000001 BNB per swap
- **Gas Strategy**: Competitive pricing for same-block inclusion
- **RPC Endpoints**: Multiple BSC RPCs for redundancy

## Important Notes

- Ensure sufficient BNB balance for swaps + gas fees
- Monitor gas prices during high network activity
- Test with small amounts first
- Use at your own risk

## Requirements

- Node.js
- BSC wallet with BNB balance
- WebSocket provider (QuickNode recommended)

tx: https://bscscan.com/tx/0xf1b051195154f2e8aef017a367f1cee6332323fbec9f5f465381aaf505514fdf

Developer: [@Manokil](https://t.me/Rust0x_726)
