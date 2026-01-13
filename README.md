# Gold-Micro-Trading-Strategy
Gold-Micro-Trading-Strategy
//+------------------------------------------------------------------+
//|                                        Gold_H1_Pro_Momentum.mq4  |
//|                                  Copyright 2024, TradingBot      |
//|                                  Optimized for Gold 1:3 RR       |
//+------------------------------------------------------------------+
#property copyright "Copyright 2024"
#property strict

//--- Input Parameters
input double Lots          = 0.01;      // Micro Account Lot Size
input int    SMA_Period    = 50;        // Trend Filter (Simple Moving Average)
input int    RSI_Period    = 14;        // Momentum Filter (RSI)
input int    ATR_Period    = 14;        // Volatility Period for Stops
input double SL_Multiplier = 2.0;       // Stop Loss = 2x ATR
input double TP_Multiplier = 6.0;       // Take Profit = 6x ATR (1:3 Ratio)
input int    MagicNumber   = 999222;    // Unique ID for this EA

//+------------------------------------------------------------------+
//| Expert tick function                                             |
//+------------------------------------------------------------------+
void OnTick()
{
   // 1. Check if we already have an open trade
   if(OrdersTotal() > 0) {
      for(int i=OrdersTotal()-1; i>=0; i--) {
         if(OrderSelect(i, SELECT_BY_POS) && OrderMagicNumber() == MagicNumber) return;
      }
   }

   // 2. Indicator Data
   double sma50  = iMA(Symbol(), PERIOD_H1, SMA_Period, 0, MODE_SMA, PRICE_CLOSE, 0);
   double rsiNow = iRSI(Symbol(), PERIOD_H1, RSI_Period, PRICE_CLOSE, 0);
   double rsiPre = iRSI(Symbol(), PERIOD_H1, RSI_Period, PRICE_CLOSE, 1);
   double atr    = iATR(Symbol(), PERIOD_H1, ATR_Period, 0);
   double price  = Close[0];

   if(atr <= 0) return; // Wait for data to load

   // 3. BUY Logic (Trend Up + RSI Cross Above 50)
   if(price > sma50 && rsiPre <= 50 && rsiNow > 50)
   {
      double sl = Ask - (atr * SL_Multiplier);
      double tp = Ask + (atr * TP_Multiplier);
      
      SendGoldOrder(OP_BUY, Ask, sl, tp);
   }

   // 4. SELL Logic (Trend Down + RSI Cross Below 50)
   if(price < sma50 && rsiPre >= 50 && rsiNow < 50)
   {
      double sl = Bid + (atr * SL_Multiplier);
      double tp = Bid - (atr * TP_Multiplier);
      
      SendGoldOrder(OP_SELL, Bid, sl, tp);
   }
}

//--- Robust Order Execution Function
void SendGoldOrder(int type, double price, double sl, double tp)
{
   int ticket = OrderSend(Symbol(), type, Lots, price, 3, 
                         NormalizeDouble(sl, Digits), 
                         NormalizeDouble(tp, Digits), 
                         "Gold 1:3 RR", MagicNumber, 0, (type==OP_BUY?clrGold:clrRed));
   
   if(ticket > 0) Print("Gold Trade Opened: ", ticket);
   else Print("Order Failed. Error: ", GetLastError());
}
