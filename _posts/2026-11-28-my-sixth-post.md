---
layout: single
title: "Can Machine Learning Help Make Better Trading Decisions?"
date: 2026-11-28
author: "Cheng Qu"
categories: [blog]
tags: [ML]
---

Predicting the stock market is notoriously difficult. Stock prices are influenced by countless factors, from company performance and investor sentiment to economic conditions and unexpected events.

Instead of trying to predict exactly where a stock's price will go, I explored using machine learning to decide when to buy, sell, or stay out of the market.

## Turning Market Signals into Decisions

When looking at a stock, traders often rely on indicators to understand what is happening in the market. For example, is the price trending upward? Has it moved unusually far from its recent average? Is the overall market becoming more volatile?

I used three indicators to help describe these market conditions:

- **Moving Average:** Helps identify how the current price compares to its recent trend.
- **Bollinger Bands:** Provides context for whether a price is relatively high or low compared with its recent fluctuations.
- **VIX:** Gives an indication of broader market volatility and investor uncertainty.

Individually, these indicators don't tell us what to do. But together, they provide signals that may help identify patterns associated with future market movements.

## Why I Used Classification

Rather than asking a machine-learning model to predict the exact future stock price, I framed the problem around three possible decisions:

- Buy
- Sell
- Hold

This is a classification problem. The model learns from historical market conditions and their subsequent outcomes to recognize patterns that may help determine which action to take.

I trained a model using historical data, allowing it to learn relationships between market indicators and future price movements. Instead of manually defining every trading rule, the model could learn combinations of signals from the data.

The idea is that market behavior is rarely determined by one indicator alone. A price deviation might mean something different depending on the broader market conditions. Machine learning provides a way to capture these relationships.

## From Predictions to a Trading Strategy

Once the model produces a trading decision, that prediction needs to translate into an actual portfolio position.

For example, a BUY prediction might result in entering a long position, while a SELL prediction could result in entering a short position. A HOLD prediction would mean staying out of the market.

I compared this learned strategy against a manually designed strategy based on predefined indicator rules and a benchmark representing a simple buy-and-hold approach.

The goal was to see whether the model could discover useful trading patterns beyond what I could explicitly define myself.

## What I Found

In my experiments, the machine-learning strategy performed better than both the manual strategy and the benchmark across the in-sample and out-of-sample comparisons.

I also explored how trading costs affected the strategy. As the cost of executing trades increased, the strategy generally became less profitable and traded less frequently.

This was an interesting observation: a trading strategy isn't just about identifying opportunities. It also needs to consider whether those opportunities are worth acting on.

For the full strategy evaluation and results, see the [project report (PDF)]({{ '/assets/reports/p8_strategyEval_report.pdf' | relative_url }}).

## What I Learned

The biggest takeaway was that machine learning is often more useful when we focus on the decision we need to make rather than simply predicting a number.

Predicting tomorrow's stock price is one problem. Deciding whether today's market conditions justify taking a position is another.

By framing trading as a classification problem, I was able to build a model that learned from historical market patterns and translated its predictions into actionable trading decisions.

Of course, historical performance doesn't guarantee future results, especially in financial markets. But the project was a valuable exercise in applying machine learning to a real-world decision-making problem, experimenting with different approaches, and evaluating how a model behaves under different conditions.

Sometimes the most important part of building an ML system isn't choosing the algorithm. It's choosing the right problem to solve.