# Strategy Execution Flow - Code Reference Guide

This document provides specific file locations and code line numbers for each phase of the strategy execution flow.

---

## Table of Contents
1. [UI Layer Entry Point](#ui-layer-entry-point)
2. [Hook Layer State Management](#hook-layer-state-management)
3. [Engine Initialization](#engine-initialization)
4. [Configuration & Validation](#configuration--validation)
5. [Data Providers](#data-providers)
6. [WebSocket Management](#websocket-management)
7. [Signal Generation](#signal-generation)
8. [Order Execution](#order-execution)
9. [Position Monitoring](#position-monitoring)
10. [Event System](#event-system)

---

## UI Layer Entry Point

### Start Button Handler
**File**: `src/components/auto-trade-tab.tsx`

```
Line ~1870: Start button definition
Line ~1872: onClick handler
Line ~1875: Validation checks

Handler:
├─ Check isConnected status
├─ Check manualTradingConfig is set
├─ Validate autoTradeConfig
└─ Call startAutoTrade()
```

**Code Location**:
```typescript
// Around line 1870-1900
<Button 
  onClick={() => handleStartAutoTrade()}
  disabled={!isConnected || !manualTradingConfig}
>
  اجرای استراتژی
</Button>
```

**Related Logs Display**:
- Line ~2400-2500: AutoTradeLogs section
- Line ~2600-2700: Strategy signals display
- Line ~2800-2900: Signal execution history

---

## Hook Layer State Management

### useAutoTradeEngine Hook
**File**: `src/hooks/use-auto-trade-engine.ts`

**Key Entry Point**:
```
Line 58: useAutoTradeEngine() function definition
Line 62: AutoTradeEngine instance creation (singleton)
Line 70: Event subscription setup
Line 87: startAutoTrade implementation
```

**Event Subscriptions**:
```typescript
Line 70-130:
├─ 'started' event
├─ 'stopped' event
├─ 'signal' event → setStrategySignals
├─ 'tradeExecuted' event → position update
├─ 'tradeError' event → error handling
└─ 'statusUpdate' event → status tracking
```

**startAutoTrade Method**:
```
Line 87-150: startAutoTrade(config)
├─ Line 90: Validate config
├─ Line 95: Create engine if needed
├─ Line 105: Call engine.start(config)
├─ Line 110: Set autoTradeError state
├─ Line 120: Update UI status
└─ Line 130: Return success status
```

---

## Engine Initialization

### AutoTradeEngine Start Method
**File**: `src/lib/auto-trade-engine.ts`

**Main start() Method**:
```
Line 58-99: public start(config: AutoTradeConfig)
├─ Line 59: Check if already active
├─ Line 68: Validate configuration
├─ Line 75: Activate strategy
├─ Line 82-86: Initialize state
├─ Line 91: Start check interval
└─ Line 93: Emit 'started' event
```

**Configuration Validation**:
```
Line 209-221: validateConfig(config)
├─ config.symbol exists
├─ config.timeframe valid
├─ config.amount > 0
├─ config.leverage valid
├─ config.marginMode valid
└─ config.strategy exists
```

**Check Interval**:
```
Line 247-254: startCheckInterval()
├─ Emits status every 5 seconds
├─ Line 251: emit('statusUpdate', status)
└─ Contains: isActive, config, bufferSize, lastSignalTime
```

---

## Configuration & Validation

### AutoTradeConfig Interface
**File**: `src/lib/auto-trade-engine.ts` (Line 7-25)

```typescript
interface AutoTradeConfig {
  symbol: string;              // Line 8
  timeframe: string;           // Line 9
  amount: number;              // Line 10
  amountUnit: 'usdt' | 'coin'; // Line 11
  leverage: number;            // Line 12
  marginMode: 'cross' | 'isolated'; // Line 13
  takeProfitPercent: number;   // Line 14
  stopLossPercent: number;     // Line 15
  enableTakeProfit: boolean;   // Line 16
  enableStopLoss: boolean;     // Line 17
  enableTrailingTP: boolean;   // Line 20
  enableTrailingSL: boolean;   // Line 21
  trailingDistance: number;    // Line 22
  strategy: string;            // Line 23
  strategyParams: Record<string, any>; // Line 24
}
```

### Configuration Sync in UI
**File**: `src/components/auto-trade-tab.tsx`

```
Lines 106-122: Local autoTradeConfig state
Lines 131-134: strategyConfig state
Lines 200-210: UI form fields for configuration

Sync Logic:
├─ Lines 601-630: Force sync on config change
├─ Lines 693-743: Bidirectional sync
└─ Lines 745-793: Notify parent of changes
```

---

## Data Providers

### Fetching Historical Candles
**File**: `src/lib/coinex-api.ts`

**fetchHistoricalCandles Method**:
```
Line search: async fetchHistoricalCandles(symbol, timeframe, limit)

Process:
1. Map timeframe (5m → 5min)
2. Build API endpoint
3. Set up credentials
4. Make HTTP request
5. Parse response
6. Return candle array
```

**Called From**:
```
File: src/components/auto-trade-tab.tsx
Line ~1508-1520:
└─ Called during executeAutoStrategy()
   ├─ Sets config
   ├─ Fetches candles
   ├─ Handles errors
   └─ Falls back to mock data
```

**Candle Data Structure**:
```typescript
// Line ~1529-1536
CandleData[] = [
  {
    timestamp: number,
    open: number,
    high: number,
    low: number,
    close: number,
    volume: number
  }
]
```

### Mock Data Fallback
**File**: `src/lib/data-providers.ts`

```
Lines: Search for MockDataProvider
├─ Generates synthetic candle data
├─ Realistic OHLCV patterns
├─ Used when API fails
└─ Allows development testing
```

---

## WebSocket Management

### WebSocket Manager Initialization
**File**: `src/lib/trading-engine.ts`

**initializeWebSocket Method**:
```
Line 688-754: private async initializeWebSocket()
├─ Line 691: Check for existing global WS manager
├─ Line 694: Create new WebSocketManager
│   └─ URL: wss://socket.coinex.com/v2/futures
├─ Line 700: Pass credentials (apiKey, apiSecret)
├─ Line 720-725: Delayed connection
├─ Line 744: Assign to instance wsManager
└─ Line 747-753: Set up event handlers (delayed)
```

**WebSocket Manager Class**:
**File**: `src/lib/websocket-manager.ts`

```
Line 25-200: useWebSocket hook (different from manager class)
Line 200-1201: WebSocketManager class definition

Constructor:
├─ Line ~250: Initialize with URL and credentials
├─ Line ~260: Set up message handlers
├─ Line ~270: Set up event handlers
└─ Line ~280: Create connection

Key Methods:
├─ connect()
├─ authenticate()
├─ subscribe(method, params)
├─ send(message)
├─ disconnect()
└─ forceReconnect()
```

**Authentication Process**:
```
File: src/lib/trading-engine.ts
Line 756-796: setupWebSocketHandlers()
├─ Line 759: on('open') handler
├─ Line 765-775: Authenticate call
└─ Line 782: Subscribe to data

File: src/lib/websocket-manager.ts
Authentication:
├─ Generate HMAC-SHA256 signature
├─ Include timestamp
├─ Send server.sign message
└─ Wait for authentication response (id: 999)
```

**Event Handlers**:
```
File: src/lib/trading-engine.ts
Line 756-1000: setupWebSocketHandlers()
├─ Line 759: 'open' event
├─ Line 798: 'message' event
│   └─ Line 810: Handle position updates
│   └─ Line 830: Handle state data
│   └─ Line 850: Handle candle updates
├─ Line 900: 'close' event
├─ Line 910: 'error' event
├─ Line 920: 'authenticated' event
└─ Line 930: 'authentication_failed' event
```

---

## Signal Generation

### Strategy Manager
**File**: `src/lib/strategies/strategy-manager.ts`

```
activateStrategy(name, params):
├─ Get strategy by name
├─ Update parameters
└─ Ready for calculation

calculateSignals(candles):
├─ Call strategy.calculate()
└─ Return signals array
```

### Strategy Calculation in AutoTradeTab
**File**: `src/components/auto-trade-tab.tsx`

**executeAutoStrategy Method**:
```
Line 1477-1606: executeAutoStrategy()
├─ Line 1479: Check if strategy configured
├─ Line 1487-1488: Get strategy config
├─ Line 1491-1503: Map timeframe
├─ Line 1507-1526: Fetch candles
│   └─ Handle errors and fallback
├─ Line 1529-1536: Convert to CandleData
├─ Line 1539: Get strategy from manager
├─ Line 1544: Update strategy params
├─ Line 1546: Calculate signals
├─ Line 1551-1559: Filter signals
├─ Line 1563-1597: Process and execute trades
└─ Line 1599: Log completion
```

**Signal Structure**:
```typescript
// Generated signals from strategy
{
  type: 'buy' | 'sell',
  price: number,
  timestamp: number,
  strength?: number
}
```

**Signal Filtering**:
```
Line 1551-1559:
├─ Line 1553: Filter by strategyStartTime
├─ Line 1556: Check for duplicates
├─ Line 1569: Compare with lastExecutedSignal
└─ Line 1571-1596: Execute if valid
```

---

## Order Execution

### TradingEngine.executeManualTrade
**File**: `src/lib/trading-engine.ts`

**Method Entry Point**:
```
Line ~1700: async executeManualTrade(params)

Parameters:
├─ symbol: string
├─ side: 'buy' | 'sell'
├─ type: 'market' | 'limit'
├─ amount: number
├─ amountUnit?: 'usdt' | 'coin'
├─ leverage?: number
├─ marginMode?: 'cross' | 'isolated'
├─ takeProfitPercent?: number
├─ stopLossPercent?: number
├─ enableTakeProfit?: boolean
├─ enableStopLoss?: boolean
├─ enableTrailingTP?: boolean
├─ enableTrailingSL?: boolean
└─ trailingDistance?: number
```

**Execution Flow**:
```
Line 1700-1900: executeManualTrade
├─ Line 1710: Validate parameters
├─ Line 1720: Get current price
├─ Line 1730: Calculate position size
├─ Line 1740: Calculate TP/SL prices
├─ Line 1750: Build order parameters
├─ Line 1760: Call coinexAPI.placeOrder
├─ Line 1770: Handle order response
├─ Line 1780: Create position object
├─ Line 1790: Add to positions array
├─ Line 1800: Log position opened
├─ Line 1810: Emit 'positionUpdate' event
└─ Line 1820: Return result
```

**Position Object Creation**:
```typescript
// Line ~1780-1810
{
  id: string,
  symbol: string,
  type: 'buy' | 'sell',
  entryPrice: number,
  entryTime: Date,
  size: number,
  leverage: number,
  marginMode: 'cross' | 'isolated',
  takeProfit?: number,
  stopLoss?: number,
  trailingStop?: number,
  status: 'open' | 'closed',
  unrealizedPnl?: number,
  realizedPnl?: number
}
```

### CoinEx API Order Placement
**File**: `src/lib/coinex-api.ts`

```
placeOrder(params) method:
├─ Line ~X: Build request
├─ Line ~X: Sign request with credentials
├─ Line ~X: Make API call to /v2/futures/position/open
├─ Line ~X: Parse response
└─ Line ~X: Return order ID and details
```

---

## Position Monitoring

### Position Monitor Loop
**File**: `src/lib/trading-engine.ts`

**startUpdateLoop Method**:
```
Line ~1800: private startUpdateLoop()
├─ Line 1810: Clear existing interval
├─ Line 1820: Set up new interval (typically 5 seconds)
└─ Line 1830-1900: Loop body
   ├─ Check if running
   ├─ Fetch positions from API
   ├─ Update state
   ├─ Check TP/SL conditions
   └─ Update trailing stops
```

**Position Update Processing**:
```
Line 1050-1260: processPositionData()
├─ Line 1060: Parse each position from API
├─ Line 1080: Calculate PnL
├─ Line 1100: Check if new or existing
├─ Line 1120-1150: Log position opened/closed
├─ Line 1160-1190: Log price/TP/SL updates
├─ Line 1200: Update positions array
└─ Line 1230: Emit 'positionUpdate' event
```

**Trailing Stop Updates**:
```
Line 228-298: Auto trailing stop management
├─ Line 229: startAutoTrailingMonitor()
├─ Line 260-298: updateAutoTrailingStop()
├─ Line 269-274: Calculate new stop level
├─ Line 288: Call API to update
└─ Line 292: Log update

Line 300-420: Auto trailing take profit
├─ Line 301: updateAutoTrailingTakeProfit()
├─ Line 390: Calculate new TP level
└─ Line 412: Log update
```

---

## Event System

### Event Emission Architecture
**File**: `src/lib/trading-engine.ts`

**Event Subscription Methods**:
```
Line 199-221: Event subscription system
├─ Line 199: on(event, handler)
├─ Line 206: off(event, handler)
├─ Line 216: private emit(event, data)
└─ Line 223: private updateState(updates)
```

**emitEvent Call Sites**:

1. **'stateChanged' Event**:
   ```
   Line 223-226: updateState() calls emit
   └─ Emitted whenever state changes
   └─ Consumed by UI components via hooks
   ```

2. **'started' Event**:
   ```
   File: src/lib/auto-trade-engine.ts
   Line 93: emit('started', config)
   ```

3. **'positionUpdate' Event**:
   ```
   File: src/lib/trading-engine.ts
   Line 1226-1231: emit('positionUpdate', data)
   ```

4. **'signal' Event**:
   ```
   File: src/lib/auto-trade-engine.ts
   Line 313: emit('signal', signalLog)
   ```

5. **'tradeExecuted' Event**:
   ```
   File: src/lib/auto-trade-engine.ts
   Line 357: emit('tradeExecuted', { signalLog, result })
   ```

6. **'tradeError' Event**:
   ```
   File: src/lib/auto-trade-engine.ts
   Line 360: emit('tradeError', { signalLog, error })
   ```

---

## Logging System

### Logging in TradingEngine
**File**: `src/lib/trading-engine.ts`

**addLog Method**:
```
Line 475-482: private addLog(message: string)
├─ Line 476: logger.info(message, 'TradingEngine')
├─ Line 479: Format timestamp
└─ Line 480: Add to state.logs array
```

**Logging Locations**:
```
├─ Line 592: Engine initialization
├─ Line 631: API connection test
├─ Line 640: API connection success
├─ Line 694: WebSocket connection
├─ Line 713: WebSocket authentication
├─ Line 1478: Engine start
├─ Line 1491: Engine started successfully
├─ Line 1195: Position opened
├─ Line 1202: Position closed
├─ Line 1247: Balance updated
└─ (Many more throughout)
```

### Logging in AutoTradeTab
**File**: `src/components/auto-trade-tab.tsx`

**Auto Trade Logging**:
```
Line 158-170: autoTradeLogs state
Line 173-178: addAutoTradeLog function
├─ Line 174: Get current timestamp
├─ Line 175: Format log message
├─ Line 176: Add to autoTradeLogs state
└─ Line 177: Console.log

Log Persistence:
├─ Line 631-640: Save to localStorage
├─ Line 1632-1640: Persist strategy status
└─ Auto-save on every state change
```

---

## State Flow Tracking

### TradingEngineState Interface
**File**: `src/lib/trading-engine.ts`

**State Structure** (Line 54-83):
```typescript
interface TradingEngineState {
  isRunning: boolean;              // Line 55
  isConnected: boolean;            // Line 56
  config: TradingConfig | null;    // Line 57
  candles: any[];                  // Line 58
  positions: Position[];           // Line 59
  positionLogs: PositionLogEntry[]; // Line 60
  balance: number;                 // Line 61
  equity: number;                  // Line 62
  currentPrice: number;            // Line 64
  priceSource: string;             // Line 66
  lastPriceUpdate: Date;           // Line 67
  currentSignal: any | null;       // Line 68
  marketData: any;                 // Line 69
  performance: {                   // Line 70-79
    totalTrades: number;
    winningTrades: number;
    losingTrades: number;
    winRate: number;
    profitFactor: number;
    maxDrawdown: number;
    totalReturn: number;
    sharpeRatio: number;
  };
  logs: string[];                  // Line 80
  activePositions: any[];          // Line 81
  lastUpdate: Date | null;         // Line 82
}
```

### State Updates in Hook
**File**: `src/hooks/use-trading-engine.ts`

```
Line 28-36: Subscribe to stateChanged event
├─ Line 28: handleStateChange callback
└─ Line 29: setState(newState)

Consumed State:
├─ Line 293: isConnected (from state.isConnected)
├─ Line 294: isRunning (from state.isRunning)
├─ Line 295: balance (from state.balance)
├─ Line 296: equity (from state.equity)
├─ Line 297: positions (from state.positions)
├─ Line 299: openPositions (filtered)
├─ Line 300: closedPositions (filtered)
└─ Line 306: All other state properties
```

---

## Error Handling Chain

### Error Propagation
```
UI Component
  ↓ (Error caught)
Hook (use-auto-trade-engine.ts)
  ↓ (Sets error state)
State (autoTradeError)
  ↓ (Component shows alert)
User Feedback
```

### Error Scenarios

1. **Config Validation Error**:
   ```
   File: src/lib/auto-trade-engine.ts
   Line 209-220: validateConfig()
   └─ Emit('error', new Error(...))
   ```

2. **API Connection Error**:
   ```
   File: src/lib/trading-engine.ts
   Line 631-648: initialize() → API test
   └─ addLog() → Hook updates state
   ```

3. **Order Execution Error**:
   ```
   File: src/lib/trading-engine.ts
   Line 1900+: executeManualTrade() → catch block
   └─ addLog() and emit('tradeError', ...)
   ```

4. **WebSocket Error**:
   ```
   File: src/lib/trading-engine.ts
   Line 703-705: wsManager.on('error')
   └─ addLog() with error details
   ```

---

## Performance Metrics Calculation

### Performance Summary
**File**: `src/lib/trading-engine.ts`

**getPerformanceSummary Method**:
```
Line ~2700: getPerformanceSummary()
├─ Calculate from positions array
├─ Line ~2710: Count total trades
├─ Line ~2715: Count winning trades (pnl > 0)
├─ Line ~2720: Count losing trades (pnl < 0)
├─ Line ~2725: Calculate win rate %
├─ Line ~2730: Calculate profit factor
├─ Line ~2735: Calculate max drawdown
├─ Line ~2740: Calculate total return
└─ Line ~2745: Calculate sharpe ratio
```

---

## Summary Table: Phase to Code Mapping

| Phase | File | Key Lines | Method |
|-------|------|-----------|--------|
| UI Button Click | auto-trade-tab.tsx | 1870-1900 | handleStartAutoTrade |
| Hook State | use-auto-trade-engine.ts | 50-100 | startAutoTrade |
| Engine Init | auto-trade-engine.ts | 58-99 | start |
| Config Valid | auto-trade-engine.ts | 209-220 | validateConfig |
| Data Fetch | coinex-api.ts | ~1500 | fetchHistoricalCandles |
| WebSocket Init | trading-engine.ts | 688-754 | initializeWebSocket |
| Signal Gen | auto-trade-tab.tsx | 1477-1606 | executeAutoStrategy |
| Order Exec | trading-engine.ts | ~1700 | executeManualTrade |
| Monitoring | trading-engine.ts | 1800+ | startUpdateLoop |
| Event Emit | trading-engine.ts | 216-226 | emit / updateState |

---

## Important: Debugging Workflow

### Step 1: Check UI State
```
File: src/components/auto-trade-tab.tsx
Check:
- autoTradeConfig is set
- isConnected = true
- manualTradingConfig is available
```

### Step 2: Verify Hook
```
File: src/hooks/use-auto-trade-engine.ts
Check:
- autoTradeEngine instance created
- startAutoTrade called
- autoTradeError is null
```

### Step 3: Verify Engine
```
File: src/lib/auto-trade-engine.ts
Check:
- isActive becomes true
- Config validated
- Strategy activated
```

### Step 4: Check Data Flow
```
File: src/components/auto-trade-tab.tsx (line 1505+)
Check:
- Candles fetched
- Strategy calculated signals
- Signals filtered correctly
```

### Step 5: Verify Order Execution
```
File: src/lib/trading-engine.ts (line ~1700)
Check:
- executeManualTrade called
- Order parameters correct
- Position created
```

### Step 6: Monitor Event Flow
```
Check event emissions:
- 'signal' events fired
- 'tradeExecuted' events fired
- 'positionUpdate' events fired
```

---

## Key Takeaways

1. **Entry Point**: UI button click → `handleStartAutoTrade()`
2. **Validation**: Multi-layer validation ensures robustness
3. **Data Flow**: Real-time WebSocket + periodic API polling
4. **Signal Gen**: Strategy-based, real-time calculation
5. **Order Exec**: Atomic position creation with TP/SL
6. **Monitoring**: Continuous position monitoring and updates
7. **Events**: Comprehensive event system for UI sync
8. **Logging**: Detailed logging at each phase for debugging
