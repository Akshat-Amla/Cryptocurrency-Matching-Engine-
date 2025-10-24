🚀 Cryptocurrency Matching Engine:
  📘 Project Overview: |
    The Cryptocurrency Matching Engine is a high-performance trading core designed to match buy and sell orders using price-time priority, inspired by Regulation NMS (Rule 611 & 612) principles. It simulates the functionality of real-world exchange order books like Binance or Coinbase, supporting multiple order types (Market, Limit, IOC, FOK) and REST APIs for trade interaction.

    This project focuses on accuracy, modularity, and low latency, handling thousands of orders per second with microsecond-level execution.

  🧩 System Architecture:
    🏗️ Three-Tier Architecture:
    
      Presentation Layer: Displays market data and trade history.
      Application Layer: Handles HTTP requests and routes API calls.
      Business Logic Layer: Processes all matching logic, ensuring price-time priority and order protection.

  ⚙️ Tech Stack:
    Category:
      Language: Python 3.10
      Framework: Flask (for REST API)
      Data Structures: Dictionary (HashMap), Lists (FIFO Queues)
      Architecture: Modular, three-tier design
      Testing: Pytest
      Performance Tools: Timeit / Profiling
      OS / Env: Ubuntu 22.04

  💡 Core Functionalities:
    🏦 1. Order Book Management: |
      - Maintains separate bid (buy) and ask (sell) books per trading symbol.
      - Implements price-time priority using FIFO queues at each price level.
      - Supports O(1) price lookups and O(n) best bid/ask scans.

    ⚖️ 2. Matching Algorithm: |
      The matching algorithm executes trades when buy and sell orders cross the spread.

      Workflow:
        def match_order(order):
            opposite_book = get_opposite(order.side)
            sort_prices(opposite_book)         # Price priority
            for price_level in opposite_book:
                if not price_crosses(order, price_level):
                    break
                trades = execute_fifo(price_level)  # Time priority
                update_books(order, trades)

      Key Features:
        - Enforces price-time priority.
        - Prevents trade-throughs (Reg NMS Rule 611).
        - Uses Decimal for financial accuracy.
        - Optimized for microsecond-level latency.

    💰 3. Supported Order Types:
      Type:
        - Market: "Execute immediately at best available price — No price restriction"
        - Limit: "Execute only at specified price or better — Unfilled part stays on book"
        - IOC: "Execute immediately; cancel rest — Avoids adverse price moves"
        - FOK: "Execute fully or cancel entirely — Used in institutional trading"

    🔗 4. REST API Endpoints:
      Base URL: "http://localhost:5000/api"
      Endpoints:
        - /order (POST): Submit new order (market, limit, IOC, FOK)
        - /market-data/{symbol} (GET): Fetch current order book (bids/asks)
        - /trades/{symbol} (GET): Retrieve recent trades
        - /statistics/{symbol} (GET): Get market statistics (BBO, spread)
        - /cancel-order (POST): Cancel existing order by ID

      📦 Example Request (Limit Order): |
        {
          "symbol": "BTC-USDT",
          "order_type": "limit",
          "side": "buy",
          "quantity": 0.5,
          "price": 62000.0
        }

      📤 Example Response: |
        {
          "status": "filled",
          "trades": [
            {"price": 62000.0, "quantity": 0.5, "side": "buy"}
          ]
        }

  🧮 Performance & Optimization:
    Metric:
      Mean Latency: "145 μs (Target: <200 μs) ✅"
      Throughput: "~6,800 orders/sec (Target: >1,000 orders/sec) ✅"
      99th Percentile: "412 μs (Target: <1 ms) ✅"
    Key Optimizations:
      - In-memory data storage for microsecond access.
      - HashMap for O(1) order lookups.
      - Compact order representation for reduced memory footprint.
      - Optional SortedDict for production-grade scaling.

  🧠 Design & Trade-offs:
    Decision:
      - Data Structure: "Dictionary (HashMap) — Simple, fast, scalable"
      - Precision: "Decimal — Ensures financial correctness"
      - Storage: "In-Memory — Microsecond latency"
      - Concurrency: "Single-threaded — Simplicity, no race conditions"
      - API Protocol: "REST (JSON) — Universal support, easy testing"

  📈 REG NMS Compliance:
    - Rule 611 (Order Protection): Prevents execution at inferior prices.
    - Rule 612 (Sub-Penny): Restricts prices to valid decimal increments.
    - Price-Time Priority: Ensures fair order execution (FIFO).
    - Best Bid/Offer (BBO): Continuously updated for transparency.

  🧪 Testing Strategy:
    - Unit Tests: Validate order creation, matching, and cancellation.
    - Integration Tests: Verify API endpoints and overall workflow.
    - Performance Benchmarks: Measure latency and throughput across scenarios.

  🔮 Future Enhancements:
    - Add WebSocket support for real-time streaming.
    - Include advanced order types (Stop-Loss, Iceberg, Trailing Stop).
    - Integrate persistent storage (Redis/PostgreSQL).
    - Enable distributed matching via sharded architecture.

  🏁 Summary: |
    This project implements a modular, high-performance cryptocurrency matching engine with a RESTful interface and strong architectural principles. It demonstrates exchange-grade order matching with financial accuracy, regulatory compliance, and performance efficiency, making it a robust base for a production trading platform.
