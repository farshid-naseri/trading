# Strategy Execution Flow - Visual Diagrams

This document contains detailed visual representations of the strategy execution flow.

---

## 1. Complete End-to-End Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                                 USER INTERFACE                                       │
│                                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │  AutoTradeTab Component                                                     │   │
│  │  ┌─────────────────────────────────────────────────────────────────────┐   │   │
│  │  │ Configuration Section                                               │   │   │
│  │  │ - Symbol: XRPUSDT                                                   │   │   │
│  │  │ - Timeframe: 5m                                                    │   │   │
│  │  │ - Amount: 20                                                        │   │   │
│  │  │ - Leverage: 5                                                      │   │   │
│  │  │ - Strategy: SuperTrend                                            │   │   │
│  │  │ - TP/SL Settings                                                  │   │   │
│  │  └─────────────────────────────────────────────────────────────────────┘   │   │
│  │  ┌─────────────────────────────────────────────────────────────────────┐   │   │
│  │  │ START BUTTON (Click Here!)                                         │   │   │
│  │  └─────────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                          │                                                        │
│                          ▼                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │ Auto Trade Logs                                                             │   │
│  │ [12:30:45] 🚀 Starting auto trade...                                       │   │
│  │ [12:30:46] 🔄 Fetching fresh candle data...                               │   │
│  │ [12:30:47] ✅ Fetched 100 candles                                          │   │
│  │ [12:30:47] 🤖 Executing auto strategy...                                   │   │
│  │ [12:30:48] 📡 Auto strategy generated 50 signals, 3 new                    │   │
│  │ [12:30:48] 🎯 Auto signal: BUY at 2.5432                                   │   │
│  │ [12:30:49] ✅ Auto position opened successfully                            │   │
│  │ [12:30:49] ✅ Auto strategy execution completed                            │   │
│  │                                                                             │   │
│  │ [Active Positions]                                                          │   │
│  │ ┌─ XRPUSDT BUY @2.5432 Qty: 20 Leverage: 5x ─────────────────────────┐   │   │
│  │ │ Entry: $50.86 | Current: $50.95 | P&L: +0.18% | TP: 2.57 | SL: 2.52 │   │   │
│  │ │ [Close] [Adjust TP/SL]                                               │   │   │
│  │ └──────────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                      │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │        STATE MANAGEMENT (Zustand Hooks)        │
        │                                                │
        │  useAutoTradeEngine()                          │
        │  ├─ autoTradeEngine instance                  │
        │  ├─ isConnected: boolean                      │
        │  ├─ isInitialized: boolean                    │
        │  ├─ config: AutoTradeConfig                   │
        │  ├─ startAutoTrade(config)                    │
        │  └─ stopAutoTrade()                           │
        │                                                │
        │  useCoinExApiConfig()                         │
        │  └─ API credentials from store               │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │      AUTO-TRADE ENGINE (Core Logic)            │
        │                                                │
        │  AutoTradeEngine.start(config)                │
        │  ├─ Validate config                           │
        │  ├─ Activate strategy                         │
        │  ├─ Initialize buffers                        │
        │  ├─ Start check interval                      │
        │  └─ Emit 'started' event                      │
        │                                                │
        │  State:                                        │
        │  ├─ isActive: true                            │
        │  ├─ candleBuffer: []                          │
        │  ├─ signalLogs: []                            │
        │  └─ strategyStartTime: Date                   │
        └────────────────────────────────────────────────┘
                                 │
            ┌────────────────────┴─────────────────┐
            │                                      │
            ▼                                      ▼
┌─────────────────────────────┐    ┌──────────────────────────────┐
│  DATA PROVIDER LAYER        │    │ WEBSOCKET LAYER              │
│                             │    │                              │
│ Fetch Historical Candles    │    │ WebSocketManager             │
│ ├─ CoinEx API (primary)     │    │ ├─ URL: wss://...            │
│ │  └─ 100 candles fetched   │    │ ├─ Authenticate              │
│ └─ Mock Data (fallback)     │    │ ├─ Subscribe to streams      │
│    └─ Use if API fails      │    │ └─ Handle real-time events   │
│                             │    │                              │
│ Candle Data:                │    │ Event Handlers:              │
│ ├─ timestamp                │    │ ├─ open                      │
│ ├─ open                     │    │ ├─ authenticated             │
│ ├─ high                     │    │ ├─ message                   │
│ ├─ low                      │    │ ├─ close                     │
│ ├─ close                    │    │ └─ error                     │
│ └─ volume                   │    │                              │
└─────────────────────────────┘    └──────────────────────────────┘
            │                                      │
            └────────────────────┬─────────────────┘
                                 ▼
        ┌────────────────────────────────────────────────┐
        │     STRATEGY SIGNAL GENERATION LAYER           │
        │                                                │
        │  Strategy Manager                             │
        │  ├─ Get strategy: 'SuperTrend'               │
        │  ├─ Update params: {atrPeriod: 10, ...}      │
        │  └─ Calculate signals on new candle          │
        │                                                │
        │  Strategy Calculation:                        │
        │  ├─ Process candle buffer (100 candles)      │
        │  ├─ Calculate indicators                      │
        │  │  ├─ ATR (Average True Range)              │
        │  │  ├─ SuperTrend levels                     │
        │  │  └─ Support/Resistance                    │
        │  ├─ Generate signals                          │
        │  │  ├─ BUY signal                            │
        │  │  ├─ SELL signal                           │
        │  │  └─ NO SIGNAL                             │
        │  └─ Emit signal event                         │
        │                                                │
        │  Signal Output:                               │
        │  {                                             │
        │    type: 'buy',                               │
        │    price: 2.5432,                             │
        │    timestamp: 1732468849000,                  │
        │    strength: 0.85                             │
        │  }                                             │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │    SIGNAL VALIDATION & FILTERING LAYER         │
        │                                                │
        │  Filter Checks:                               │
        │  ├─ Signal after strategyStartTime?           │
        │  ├─ Signal not already processed?             │
        │  ├─ Signal opposite to last trade?            │
        │  └─ Valid price > 0?                          │
        │                                                │
        │  Decision Tree:                               │
        │  if (signal within time window &&             │
        │      !duplicate &&                            │
        │      (opposite or first signal)) {            │
        │    → Execute trade                            │
        │  } else {                                      │
        │    → Skip and log reason                      │
        │  }                                             │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │      ORDER EXECUTION LAYER                     │
        │                                                │
        │  TradingEngine.executeManualTrade()           │
        │                                                │
        │  1. Validate Order Parameters:                │
        │     ├─ symbol: 'XRPUSDT' ✓                   │
        │     ├─ side: 'buy' ✓                         │
        │     ├─ amount: 20 > 0 ✓                      │
        │     └─ leverage: 5 (valid) ✓                 │
        │                                                │
        │  2. Calculate Position Size:                  │
        │     ├─ Current Price: 2.5432                  │
        │     ├─ Amount: 20 coins                       │
        │     └─ Position Value: 50.86 USDT            │
        │                                                │
        │  3. Calculate TP/SL:                          │
        │     ├─ Entry: 2.5432                          │
        │     ├─ TP (1%): 2.5687                        │
        │     └─ SL (1%): 2.5177                        │
        │                                                │
        │  4. Build Order Request:                      │
        │     {                                          │
        │       market: 'XRPUSDT',                      │
        │       side: 'long',                           │
        │       amount: 20,                             │
        │       leverage: 5,                            │
        │       margin_mode: 'cross'                    │
        │     }                                          │
        │                                                │
        │  5. Submit to CoinEx API:                     │
        │     POST /v2/futures/position/open           │
        │     └─ Returns: order_id, position_id        │
        │                                                │
        │  6. Create Position Object:                   │
        │     {                                          │
        │       id: '12345',                            │
        │       symbol: 'XRPUSDT',                      │
        │       type: 'buy',                            │
        │       entryPrice: 2.5432,                     │
        │       size: 20,                               │
        │       takeProfit: 2.5687,                     │
        │       stopLoss: 2.5177,                       │
        │       status: 'open',                         │
        │       leverage: 5                             │
        │     }                                          │
        │                                                │
        │  7. Add to State:                             │
        │     state.positions.push(position)           │
        │     state.activePositions.push(position)     │
        │                                                │
        │  8. Return Result:                            │
        │     {                                          │
        │       success: true,                          │
        │       orderId: '12345',                       │
        │       message: 'Position opened'              │
        │     }                                          │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │   POSITION MONITORING & MANAGEMENT LAYER       │
        │                                                │
        │  Continuous Monitoring (every 5 seconds):     │
        │  ├─ Fetch active positions from API           │
        │  ├─ Update current prices                     │
        │  ├─ Calculate unrealized PnL                  │
        │  ├─ Check TP/SL conditions                    │
        │  └─ Update trailing stops                     │
        │                                                │
        │  For each position:                           │
        │  ├─ Calculate: PnL = (price - entry) × size  │
        │  ├─ Calculate: PnL% = (PnL / margin) × 100   │
        │  ├─ Check: if price ≥ TP → Close             │
        │  ├─ Check: if price ≤ SL → Close             │
        │  └─ Trailing: Update TP/SL if profit grows   │
        │                                                │
        │  Real-time Price Updates:                     │
        │  ├─ From WebSocket market state               │
        │  ├─ Update state.currentPrice                 │
        │  └─ Recalculate all PnLs                      │
        │                                                │
        │  Position Lifecycle:                          │
        │  open → monitoring → tp_hit/sl_hit → closed   │
        │                                                │
        │  Logging:                                     │
        │  ├─ 'opened': New position created            │
        │  ├─ 'price_update': Price changed             │
        │  ├─ 'tp_sl_update': TP/SL adjusted            │
        │  ├─ 'trailing_update': Trailing stop updated  │
        │  └─ 'closed': Position closed (reason)        │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │      EVENT EMISSION & STATE UPDATE LAYER       │
        │                                                │
        │  Events Emitted:                              │
        │  ├─ 'signal': New signal generated             │
        │  ├─ 'tradeExecuted': Order successful         │
        │  ├─ 'tradeError': Order failed                │
        │  ├─ 'positionUpdate': Position changed        │
        │  ├─ 'stateChanged': State updated             │
        │  └─ 'statusUpdate': Status heartbeat          │
        │                                                │
        │  State Updates:                               │
        │  ├─ positions: Add/update/remove              │
        │  ├─ activePositions: Filter open only         │
        │  ├─ balance: Updated from API                 │
        │  ├─ equity: balance + unrealized PnL          │
        │  ├─ currentPrice: From WebSocket              │
        │  ├─ performance: Recalculated metrics         │
        │  └─ logs: Append new entries                  │
        │                                                │
        │  Hook Subscribers:                            │
        │  ├─ useAutoTradeEngine gets updates           │
        │  ├─ useTradingEngine gets updates             │
        │  └─ Components re-render with new state       │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │   PERFORMANCE TRACKING & ANALYTICS LAYER       │
        │                                                │
        │  Metrics Calculated:                          │
        │  ├─ totalTrades: Count of all positions       │
        │  ├─ winningTrades: Count where pnl > 0        │
        │  ├─ losingTrades: Count where pnl < 0         │
        │  ├─ winRate: (winning / total) × 100          │
        │  ├─ profitFactor: grossProfit / grossLoss     │
        │  ├─ maxDrawdown: Worst peak-to-trough        │
        │  ├─ totalReturn: Sum of all realizedPnL       │
        │  └─ sharpeRatio: Risk-adjusted return         │
        │                                                │
        │  Logs Stored:                                 │
        │  ├─ Signal logs: timestamp, type, price       │
        │  ├─ Trade logs: execution, success/failure    │
        │  ├─ Position logs: entry, updates, close      │
        │  └─ Error logs: Any failures                  │
        │                                                │
        │  LocalStorage Persistence:                    │
        │  ├─ autoTradeLogs (last 1000 entries)         │
        │  ├─ autoTradeStrategyStatus                   │
        │  └─ Performance metrics                       │
        └────────────────────────────────────────────────┘
                                 │
                                 ▼
        ┌────────────────────────────────────────────────┐
        │       UI RENDERING & USER FEEDBACK             │
        │                                                │
        │  Auto Trade Tab:                              │
        │  ├─ Status indicator (active/inactive)        │
        │  ├─ Signal list (latest signals)              │
        │  ├─ Trade execution history                   │
        │  └─ Performance summary                       │
        │                                                │
        │  Position Manager:                            │
        │  ├─ Active positions table                    │
        │  │  └─ Symbol, Type, Entry, Current, P&L     │
        │  ├─ Closed positions history                  │
        │  └─ Position details/adjustment options       │
        │                                                │
        │  Live Price Display:                          │
        │  ├─ Current market price                      │
        │  ├─ 24h change %                              │
        │  └─ Volume info                               │
        │                                                │
        │  Logs View:                                   │
        │  ├─ Real-time log updates                     │
        │  ├─ Color-coded (✅ success, ❌ error)        │
        │  └─ Timestamp for each entry                  │
        └────────────────────────────────────────────────┘
```

---

## 2. Signal Generation Detailed Flow

```
┌────────────────────────────────────────────────────────────────┐
│                  NEW CANDLE RECEIVED                           │
│                                                                │
│  From WebSocket or API polling:                              │
│  {                                                             │
│    timestamp: 1732468800000,  // 2024-11-24 12:00:00         │
│    open: 2.5300,                                              │
│    high: 2.5600,                                              │
│    low: 2.5200,                                               │
│    close: 2.5432,                                             │
│    volume: 1000000                                            │
│  }                                                             │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│            CANDLE ADDED TO BUFFER                              │
│                                                                │
│  AutoTradeEngine.updateCandleData(candle)                     │
│                                                                │
│  Buffer State:                                                 │
│  ┌─ Candle #98: 2024-11-24 11:55:00                          │
│  ├─ Candle #99: 2024-11-24 11:50:00                          │
│  ├─ Candle #100: 2024-11-24 11:45:00                         │
│  └─ (new) Candle #101: 2024-11-24 12:00:00  ← Added here     │
│                                                                │
│  Size limit: Keep only 100 most recent                        │
│  → Candle #1 removed if > 100                                 │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│         CHECK FOR CANDLE CLOSURE (Timeframe Check)             │
│                                                                │
│  Current timeframe: 5 minutes = 300 seconds                   │
│                                                                │
│  Candle timing logic:                                          │
│  candleTime = floor(timestamp / (300 * 1000)) * 300 * 1000   │
│                                                                │
│  Example timestamps:                                           │
│  - 12:00:00 → candleTime = 12:00:00 (new candle)             │
│  - 12:04:59 → candleTime = 12:00:00 (same candle)            │
│  - 12:05:00 → candleTime = 12:05:00 (new candle!)            │
│                                                                │
│  if (candleTime !== lastCandleTime) {                         │
│    → NEW CANDLE DETECTED                                      │
│    → Trigger strategy execution                               │
│  }                                                             │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│         STRATEGY CALCULATION INITIATED                         │
│                                                                │
│  strategyManager.calculateSignals(candleBuffer)              │
│                                                                │
│  Input: Array of 100 candles                                  │
│  Processing:                                                   │
│  1. Calculate ATR (Average True Range)                        │
│     - Period: 10                                              │
│     - Process last 10 candles                                 │
│     - ATR value: (used in next step)                          │
│                                                                │
│  2. Calculate SuperTrend Levels                              │
│     - Basic Line = (HIGH + LOW) / 2                           │
│     - Final Line UP:                                          │
│       finalBasicUpLine = basicUpLine - (multiplier × ATR)    │
│     - Final Line DOWN:                                        │
│       finalBasicDownLine = basicDownLine + (multiplier × ATR)│
│                                                                │
│  3. Determine SuperTrend Direction                           │
│     if close > basicDownLine:                                │
│       trend = UP                                              │
│     else if close < basicUpLine:                             │
│       trend = DOWN                                            │
│     else:                                                      │
│       trend = UNCHANGED                                       │
│                                                                │
│  4. Generate Signal                                           │
│     if (trend == UP && previous_trend != UP):                │
│       signal = {type: 'buy', price: close, timestamp}        │
│     else if (trend == DOWN && previous_trend != DOWN):       │
│       signal = {type: 'sell', price: close, timestamp}       │
│     else:                                                      │
│       signal = null                                           │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│              SIGNAL GENERATED                                  │
│                                                                │
│  Output from strategy:                                         │
│  {                                                             │
│    signals: [                                                  │
│      { type: 'buy', price: 2.5432, timestamp: 1732468800000 }│
│    ],                                                          │
│    indicators: {                                               │
│      atr: 0.0234,                                             │
│      trend: 'UP',                                              │
│      basicLine: 2.5330,                                        │
│      finalLine: 2.5100                                        │
│    }                                                           │
│  }                                                             │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│           SIGNAL FILTERING & VALIDATION                        │
│                                                                │
│  Filter 1: Time Window Check                                  │
│  ├─ Strategy start time: 12:30:45                            │
│  ├─ Signal timestamp: 12:35:00                               │
│  ├─ Difference: +270 seconds (within window) ✓               │
│  └─ Result: PASS                                              │
│                                                                │
│  Filter 2: Duplicate Check                                    │
│  ├─ Signal ID: "1732468800000_buy"                           │
│  ├─ Look up in signalLogs                                    │
│  ├─ Not found ✓                                               │
│  └─ Result: PASS                                              │
│                                                                │
│  Filter 3: Signal Direction Check                             │
│  ├─ Last executed signal: SELL at 2.5200                     │
│  ├─ Current signal: BUY at 2.5432                            │
│  ├─ Opposite? YES ✓                                           │
│  └─ Result: PASS - Execute this signal!                      │
│                                                                │
│  All filters passed ✓✓✓                                       │
│  → PROCEED TO EXECUTION                                       │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│              SIGNAL LOGGED                                     │
│                                                                │
│  Add to SignalLog:                                             │
│  {                                                             │
│    id: "1732468800000_buy",                                   │
│    timestamp: 1732468800000,                                  │
│    strategy: "SuperTrend",                                    │
│    signalType: "buy",                                         │
│    price: 2.5432,                                             │
│    executed: false (will be true after execution)            │
│  }                                                             │
│                                                                │
│  Emit Event:                                                   │
│  this.emit('signal', signalLog)                               │
└────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│          TRADE EXECUTION INITIATED                             │
│                                                                │
│  executeManualTrade({                                          │
│    symbol: 'XRPUSDT',                                          │
│    side: 'buy',                                                │
│    type: 'market',                                             │
│    amount: 20,                                                 │
│    amountUnit: 'coin',                                         │
│    leverage: 5,                                                │
│    marginMode: 'cross',                                        │
│    enableTakeProfit: true,                                     │
│    enableStopLoss: true,                                       │
│    takeProfitPercent: 1.0,                                     │
│    stopLossPercent: 1.0,                                       │
│    enableTrailingTP: true,                                     │
│    enableTrailingSL: true,                                     │
│    trailingDistance: 0.5                                       │
│  })                                                             │
│                                                                │
│  → Order placed at CoinEx                                     │
│  → Position created in state                                  │
│  → Signal marked as executed                                  │
└────────────────────────────────────────────────────────────────┘
```

---

## 3. Position Lifecycle State Diagram

```
                              START
                                │
                                ▼
                    ┌───────────────────────┐
                    │   SIGNAL GENERATED    │
                    │  (BUY/SELL at price)  │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  ORDER VALIDATION     │
                    │  - Check balance      │
                    │  - Check leverage     │
                    │  - Verify parameters  │
                    └───────────┬───────────┘
                                │
                        ┌───────┴────────┐
                        │                │
                        ▼ (PASS)         ▼ (FAIL)
                    ┌─────────┐     ┌─────────┐
                    │  ORDER  │     │ CANCEL  │
                    │ PLACED  │     │ SIGNAL  │
                    └────┬────┘     │ & LOG   │
                         │          │ ERROR   │
                         │          └────┬────┘
                         │               │
                         ▼               ▼
            ┌────────────────────────────┴────┐
            │     POSITION CREATED            │
            │                                 │
            │  id: 'pos_12345'               │
            │  symbol: XRPUSDT               │
            │  type: BUY                     │
            │  entry: 2.5432                 │
            │  size: 20 coins                │
            │  entry_time: 2024-11-24 12:00 │
            │  status: OPEN                  │
            │  TP: 2.5687 (1% profit)       │
            │  SL: 2.5177 (1% loss)         │
            │  unrealized_pnl: 0            │
            │                                │
            │  Event: 'tradeExecuted'       │
            └────────────┬───────────────────┘
                         │
                         ▼
        ┌────────────────────────────────────┐
        │   POSITION MONITORING STARTS       │
        │   (5 second update interval)       │
        │                                    │
        │   For each update:                │
        │   1. Fetch position from API      │
        │   2. Get current price            │
        │   3. Calculate unrealized PnL     │
        │   4. Check TP/SL conditions       │
        │   5. Update trailing stops        │
        │   6. Emit positionUpdate event    │
        └────────────┬───────────────────────┘
                     │
        ┌────────────┴──────────────┬──────────────────┐
        │                           │                  │
        ▼                           ▼                  ▼
    ┌────────┐               ┌──────────┐        ┌────────┐
    │ PRICE  │               │ AT ENTRY │        │ PRICE  │
    │ RISES  │               │          │        │ FALLS  │
    │        │               │  P&L=0   │        │        │
    └───┬────┘               │          │        └───┬────┘
        │                    └──────────┘            │
        ▼                                             ▼
    ┌─────────────┐     PROFIT GROWS      ┌─────────────┐
    │ P&L = +0.5% │◄──────────────────────►│ P&L = -0.5% │
    │ Update TP ↑ │     LOSS GROWS        │ Update SL ↓ │
    │ Move SL ↑   │                       │ Move TP ↓   │
    └──────┬──────┘                       └──────┬──────┘
           │                                     │
           └────────────┬──────────────────┬─────┘
                        │                  │
                        ▼                  ▼
            ┌────────────────────┐  ┌────────────────┐
            │  TAKE PROFIT HIT   │  │  STOP LOSS HIT │
            │  Price ≥ 2.5687    │  │  Price ≤ 2.5177
            │                    │  │                │
            │  P&L = +0.99%      │  │  P&L = -1.01%  │
            │  realized_pnl:     │  │  realized_pnl: │
            │  +25.36 USDT       │  │  -25.36 USDT   │
            └────────┬───────────┘  └────────┬───────┘
                     │                       │
                     │ CLOSE ORDER          │ CLOSE ORDER
                     │ PLACED               │ PLACED
                     │                       │
                     └───────────┬───────────┘
                                 ▼
                    ┌──────────────────────┐
                    │  POSITION CLOSED     │
                    │                      │
                    │  status: CLOSED      │
                    │  exit_price: 2.5687  │
                    │  exit_time: now()    │
                    │  duration: 300 secs  │
                    │  realized_pnl: +25.36│
                    │  pnl_percent: +0.99% │
                    │                      │
                    │  Event: 'positionUpdate'
                    │  (positionStatusChanged=true)
                    │  Event: 'stateChanged'
                    └─────────┬────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │  POSITION MOVED TO   │
                    │  CLOSED HISTORY      │
                    │                      │
                    │  - Shown in history  │
                    │  - Available for     │
                    │    analysis          │
                    │  - Contributes to    │
                    │    performance stats │
                    │                      │
                    │  Performance Update: │
                    │  ├─ +1 total trade   │
                    │  ├─ +1 winning trade │
                    │  ├─ +0.99% to return │
                    │  └─ Update win rate  │
                    └─────────┬────────────┘
                              │
                              ▼
                           END
```

---

## 4. Error Handling Flow

```
                         ERROR OCCURS
                              │
                ┌─────────────┴─────────────┐
                │                           │
                ▼                           ▼
        ┌───────────────┐        ┌───────────────┐
        │ CONFIGURATION │        │ RUNTIME ERROR │
        │    ERROR      │        │               │
        └───────┬───────┘        └───────┬───────┘
                │                        │
        ┌───────┴──────┐        ┌────────┴────────┐
        │              │        │                 │
        ▼              ▼        ▼                 ▼
    ┌────────┐  ┌──────────┐ ┌────────┐  ┌──────────────┐
    │INVALID │  │STRATEGY  │ │INVALID │  │ API TIMEOUT  │
    │SYMBOL  │  │NOT FOUND │ │AMOUNT  │  │ /FAILURE     │
    └───┬────┘  └────┬─────┘ └───┬────┘  └────┬─────────┘
        │            │           │            │
        └────────────┼───────────┴────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │  ERROR DETECTED        │
        │                        │
        │ emit('error', Error)   │
        │                        │
        │ addLog(error message)  │
        └────────┬───────────────┘
                 │
                 ▼
        ┌────────────────────────┐
        │  HOOK CATCHES ERROR    │
        │                        │
        │ autoTradeError state   │
        │ updated               │
        └────────┬───────────────┘
                 │
                 ▼
        ┌────────────────────────┐
        │  UI DISPLAYS ERROR     │
        │                        │
        │ Show error alert       │
        │ Log to autoTradeLogs   │
        │ Display error icon     │
        └────────┬───────────────┘
                 │
        ┌────────┴─────────────┐
        │                      │
        ▼                      ▼
    ┌────────┐         ┌────────────┐
    │ USER   │         │ AUTOMATIC  │
    │ CLICKS │         │ RECOVERY   │
    │ RETRY  │         │ (if applicable)
    └───┬────┘         └────┬───────┘
        │                   │
        │    ┌──────────────┘
        │    │
        ▼    ▼
    ┌──────────────┐
    │ RETRY LOGIC  │
    │              │
    │ - Validate   │
    │   config     │
    │ - Check API  │
    │ - Restart    │
    │   engine     │
    └────┬─────────┘
         │
    ┌────┴──────┐
    │            │
    ▼            ▼
┌────────┐  ┌─────────┐
│SUCCESS │  │ FAILURE │
│RETRY   │  │ RETRY   │
└────┬───┘  └────┬────┘
     │           │
     ▼           ▼
┌────────┐  ┌─────────────┐
│RESUME  │  │ GIVE UP &   │
│TRADING │  │ NOTIFY USER │
└────────┘  │ WAIT FOR    │
            │ MANUAL      │
            │ RETRY       │
            └─────────────┘
```

---

## 5. WebSocket Communication Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                   CLIENT (Browser)                             │
│                                                                │
│  TradingEngine Instance                                        │
│  └─ WebSocketManager (Singleton)                             │
│     └─ WebSocket Connection                                  │
└────────────────────────────────────────────────────────────────┘
                            │
                            │ wss://socket.coinex.com/v2/futures
                            │
                            ▼
┌────────────────────────────────────────────────────────────────┐
│                   COINEX SERVER                                │
│                                                                │
│  WebSocket Handler                                             │
│  ├─ Authenticate clients                                      │
│  ├─ Manage subscriptions                                      │
│  ├─ Broadcast market data                                     │
│  ├─ Process position updates                                  │
│  └─ Send real-time events                                    │
└────────────────────────────────────────────────────────────────┘


HANDSHAKE SEQUENCE:
─────────────────

1. CONNECT REQUEST
   Browser ──WebSocket──► CoinEx
   └─ Establish TCP connection
   └─ Upgrade to WebSocket protocol

2. CONNECTION OPEN
   CoinEx ──'open' event──► Client
   └─ Connection established

3. AUTHENTICATION
   Client ──POST /v2/sign──► CoinEx
   {
     method: 'server.sign',
     params: {
       access_id: 'api_key',
       signed_str: 'HMAC_SHA256(timestamp, secret)',
       timestamp: Date.now()
     },
     id: 999
   }

4. AUTHENTICATION RESPONSE
   CoinEx ──Response (id:999)──► Client
   {
     id: 999,
     code: 0,  // 0 = success
     message: 'Authenticated'
   }
   └─ If code != 0: Authentication Failed

5. SUBSCRIBE TO STREAMS
   Client ──SUBSCRIBE──► CoinEx
   {
     method: 'subscribe',
     params: [
       'state.update@XRPUSDT',
       'position.update@XRPUSDT',
       'candle.update@XRPUSDT@5m'
     ]
   }

6. SUBSCRIPTION CONFIRMATION
   CoinEx ──Subscribe Response──► Client
   {
     method: 'subscribe',
     params: [...]
   }

7. REAL-TIME UPDATES (CONTINUOUS)
   CoinEx ──Market State──► Client
   {
     method: 'state.update',
     params: [{
       market: 'XRPUSDT',
       last: '2.5432',
       open: '2.5300',
       high: '2.5600',
       low: '2.5200',
       volume: '1000000'
     }]
   }

   CoinEx ──Position Update──► Client
   {
     method: 'position.update',
     params: [{
       market: 'XRPUSDT',
       side: 'long',
       leverage: '5',
       amount: '20',
       entry_price: '2.5432',
       unrealized_pnl: '50',
       margin_rate: '20%',
       take_profit_price: '2.5687',
       stop_loss_price: '2.5177'
     }]
   }

   CoinEx ──Candle Update──► Client
   {
     method: 'candle.update',
     params: [{
       market: 'XRPUSDT',
       period: '5m',
       open: '2.5432',
       high: '2.5600',
       low: '2.5200',
       close: '2.5550',
       volume: '2000000',
       ts: 1732468800000
     }]
   }

8. UNSUBSCRIBE
   Client ──UNSUBSCRIBE──► CoinEx
   {
     method: 'unsubscribe',
     params: ['state.update@XRPUSDT']
   }

9. CLOSE CONNECTION
   Client ──Close──► CoinEx
   └─ Connection terminated


MESSAGE HANDLING IN CLIENT:
──────────────────────────

On Message Received:
├─ Parse JSON
├─ Check message type (method)
├─ Route to handler:
│  ├─ 'state.update' → processStateData()
│  ├─ 'position.update' → processPositionData()
│  ├─ 'candle.update' → processCandleData()
│  └─ Other → Log warning
├─ Emit events
└─ Update state

Error Handling:
├─ Parse Error → Log and skip
├─ Connection Error → Reconnect logic
├─ Auth Failure → Notify user
└─ Update Timeout → Retry


RECONNECTION LOGIC:
──────────────────

Connection Lost
      │
      ▼
Exponential Backoff:
├─ Attempt 1: 1 second
├─ Attempt 2: 2 seconds
├─ Attempt 3: 4 seconds
├─ Attempt 4: 8 seconds
├─ Attempt 5: 16 seconds
└─ Continue until max attempts (10)

Each Attempt:
├─ Connect
├─ Authenticate
├─ Resubscribe
└─ Resume streaming

Max Attempts Reached:
└─ Notify user: "Connection lost"
└─ Fall back to HTTP API polling
```

---

## 6. Data Transformation Pipeline

```
Raw Candle Data (CoinEx API)
│
│ JSON Response:
│ {
│   status: 'ok',
│   data: [
│     {
│       time: 1732468800,        ← seconds
│       open: '2.5300',          ← strings
│       high: '2.5600',
│       low: '2.5200',
│       close: '2.5432',
│       volume: '1000000'
│     }
│   ]
│ }
│
▼
Parse and Normalize
│
│ Convert:
│ - time (seconds) → timestamp (ms)
│ - Strings → Numbers
│ - Add calculated fields
│
▼
Internal Candle Format
│
│ {
│   timestamp: 1732468800000,  ← milliseconds
│   open: 2.5300,              ← numbers
│   high: 2.5600,
│   low: 2.5200,
│   close: 2.5432,
│   volume: 1000000,
│   change: 0.52,              ← calculated: (close-open)/open*100
│   hl2: 2.5400                ← calculated: (high+low)/2
│ }
│
▼
AutoTradeEngine Candle Buffer
│
│ Buffer size: 100 candles (FIFO)
│ [
│   Candle #1 (oldest),
│   Candle #2,
│   ...
│   Candle #100 (newest)
│ ]
│
▼
Strategy Calculation Input
│
│ Convert to CandleData[] format:
│ [
│   { timestamp, open, high, low, close, volume },
│   { timestamp, open, high, low, close, volume },
│   ...
│ ]
│
▼
Strategy Processing (SuperTrend Example)
│
│ 1. Calculate ATR (using last 10 candles):
│    ATR = Average(TR values)
│
│ 2. Calculate Basic Lines:
│    basicUp = (HIGH + LOW) / 2 + (multiplier × ATR)
│    basicDn = (HIGH + LOW) / 2 - (multiplier × ATR)
│
│ 3. Calculate Final Lines (with smoothing):
│    finalUp = MIN(basicUp, prevFinalUp)
│    finalDn = MAX(basicDn, prevFinalDn)
│
│ 4. Determine Trend:
│    if close > finalDn: TREND = UP
│    else if close < finalUp: TREND = DOWN
│
│ 5. Generate Signal (on trend change):
│    if TREND changed from DOWN to UP: BUY
│    if TREND changed from UP to DOWN: SELL
│
▼
Signal Output
│
│ {
│   type: 'buy' | 'sell',
│   price: 2.5432,
│   timestamp: 1732468800000,
│   strength: 0.85
│ }
│
▼
Signal Validation Filters
│
│ 1. Time window check
│ 2. Duplicate check
│ 3. Direction check (opposite to last)
│ 4. Price validity check
│
▼
Order Parameters Construction
│
│ From Signal + Config:
│ {
│   symbol: 'XRPUSDT',
│   side: 'buy',                    ← from signal type
│   type: 'market',
│   amount: 20,                     ← from config
│   amountUnit: 'coin',
│   leverage: 5,
│   marginMode: 'cross',
│   currentPrice: 2.5432,           ← from signal price
│   takeProfitPercent: 1.0,
│   stopLossPercent: 1.0
│ }
│
▼
Position Creation
│
│ Calculated values:
│ ├─ Entry price: 2.5432
│ ├─ TP price: 2.5687 (entry × 1.01)
│ ├─ SL price: 2.5177 (entry × 0.99)
│ ├─ Margin required: (50.86 USDT) / 5 = 10.17 USDT
│ └─ Status: 'open'
│
▼
Position in State
│
│ Added to state.positions:
│ {
│   id: 'pos_12345',
│   symbol: 'XRPUSDT',
│   type: 'buy',
│   entryPrice: 2.5432,
│   size: 20,
│   status: 'open',
│   takeProfit: 2.5687,
│   stopLoss: 2.5177,
│   leverage: 5,
│   marginMode: 'cross'
│ }
│
▼
Real-time Monitoring Updates
│
│ Every 5 seconds:
│ - Fetch current price: 2.5550
│ - Calculate PnL: (2.5550 - 2.5432) × 20 = 0.236 USDT
│ - Calculate PnL%: 0.236 / 50.86 × 100 = 0.46%
│ - Update state
│ - Check TP/SL conditions
│
▼
Position State Updates
│
│ {
│   id: 'pos_12345',
│   ...
│   currentPrice: 2.5550,        ← real-time
│   unrealizedPnl: 0.236,
│   unrealizedPnlPercent: 0.46%
│ }
│
▼
Closing Decision
│
│ Check conditions:
│ ├─ Price ≥ TP? 2.5550 ≥ 2.5687? NO
│ ├─ Price ≤ SL? 2.5550 ≤ 2.5177? NO
│ └─ Manual close? User initiated?
│
│ If any YES → Close position
│
▼
Closed Position Record
│
│ {
│   id: 'pos_12345',
│   ...
│   status: 'closed',            ← changed
│   exitPrice: 2.5550,            ← set
│   exitTime: now(),              ← set
│   realizedPnl: 0.236,           ← calculated
│   realizedPnlPercent: 0.46%
│ }
│
▼
Performance Metrics Update
│
│ totalTrades: 1
│ winningTrades: 1
│ winRate: 100%
│ totalReturn: 0.236 USDT
│ profitFactor: ∞ (no losing trades)
│ maxDrawdown: 0%
```

---

## 7. State Update Propagation

```
TradingEngine State Change
      │
      ├─ updateState(updates)
      │  └─ emit('stateChanged', newState)
      │
      ▼
Hook Subscriber (use-trading-engine.ts)
      │
      ├─ handleStateChange(newState)
      │  └─ setState(newState)  [React state]
      │
      ▼
Hook Returns Updated Values
      │
      ├─ state.positions
      ├─ state.balance
      ├─ state.equity
      ├─ state.currentPrice
      ├─ state.marketData
      ├─ state.performance
      └─ state.logs
      │
      ▼
Component Reads Hook Return
      │
      ├─ TradingDashboard
      ├─ PositionManager
      ├─ AutoTradeTab
      └─ LivePriceDisplay
      │
      ▼
Component Uses New Data
      │
      ├─ Calculate derived state
      ├─ Format for display
      ├─ Trigger conditional renders
      └─ Update UI elements
      │
      ▼
Browser Renders Update
      │
      ├─ DOM reconciliation
      ├─ CSS changes
      ├─ Component re-renders (affected only)
      └─ User sees new data
```

---

This concludes the visual representation guide for the strategy execution flow.
