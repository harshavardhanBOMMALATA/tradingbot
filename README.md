# Binance Futures Testnet Trading Bot

## Overview

This project is a simplified Trading Bot built in Python that interacts with the Binance Futures Testnet (USDT-M).

It allows users to place MARKET and LIMIT orders via a command-line interface (CLI) with proper validation, structured logging, and clean modular architecture.

This project was developed as part of an internship selection assignment.

---

## Features

- Place MARKET orders (BUY / SELL)
- Place LIMIT orders (BUY / SELL)
- Binance Futures Testnet integration
- Structured project architecture
- Input validation with clear error messages
- Centralized logging to file
- Clean, formatted CLI output
- Environment variable-based API credential handling

---

## Project Structure

binance-futures-trading-bot/

│

├── bot/

│   ├── client.py

│   ├── orders.py

│   ├── validators.py

│   └── logging_config.py

│

├── cli.py

├── requirements.txt

├── .gitignore

├── README.md

└── logs/

---

## Requirements

- Python 3.9+
- Binance Futures Testnet account
- API Key and Secret

---

## Setup Instructions

### 1. Clone Repository

git clone https://github.com/harshavardhanBOMMALATA/binance-futures-trading-bot.git 
cd binance-futures-trading-bot

### 2. Create Virtual Environment (Optional but Recommended)

python -m venv venv  
venv\Scripts\activate   (Windows)

### 3. Install Dependencies

pip install -r requirements.txt

### 4. Configure Environment Variables

Create a .env file in the root directory:

API_KEY=your_testnet_api_key  
API_SECRET=your_testnet_secret_key  

⚠️ Do not commit your .env file.

---

## Usage Examples

### MARKET Order

python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.002

### LIMIT Order

python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.002 --price 60000

---

## Sample Output

==================================================  
ORDER REQUEST  
--------------------------------------------------  
Timestamp : 2026-02-20 13:00:27+00:00  
Symbol    : BTCUSDT  
Side      : BUY  
Type      : MARKET  
Quantity  : 0.002  
==================================================  

==================================================  
ORDER RESPONSE  
--------------------------------------------------  
Order ID      : 12416566728  
Status        : NEW  
Executed Qty  : 0.000  
Avg Price     : 0.00  
==================================================  

---

## Logging

All API requests, responses, and errors are logged to:

logs/trading.log

The logging system captures:
- Order request parameters
- Full Binance API response
- Exceptions and error messages

Logs are structured and timestamped for traceability.

---

## Assumptions

- This bot operates only on Binance Futures Testnet.
- Minimum notional requirement (100 USDT) must be satisfied for order placement.
- The user provides valid trading symbols supported by Binance Futures.

---

## Evaluation Criteria Coverage

- Correctness: Successfully places MARKET and LIMIT orders on Testnet.
- Code Quality: Modular structure with separation of concerns.
- Validation & Error Handling: Input validation and exception handling implemented.
- Logging Quality: Structured logging without exposing sensitive credentials.
- Clear Documentation: Setup and usage instructions provided.

---

## Disclaimer

This project is intended for educational and evaluation purposes only.  
It interacts exclusively with Binance Futures Testnet and does not execute real trades on live markets.

---

## Contact

Harshavardhan Bommalata  
Email: hbommalata@gmail.com  
GitHub: https://github.com/harshavardhanBOMMALATA

For any questions or clarifications regarding this project, feel free to reach out.
