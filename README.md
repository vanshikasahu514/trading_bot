## How to Run

1. Create virtual environment
   python -m venv venv
   venv\Scripts\activate

2. Install dependencies
   pip install -r requirements.txt

3. Add .env file with Binance testnet keys

4. Place Market Order
   python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

5. Place Limit Order
   python cli.py --symbol BTCUSDT --side BUY --type LIMIT --quantity 0.001 --price 50000
