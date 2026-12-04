# Agent Checkout

**Turn an AI shopping recommendation into a user-controlled checkout.**

跨 AI 平台的結帳與安全授權工具｜創業競賽公開展示

## Why Agent Checkout?

AI assistants can help consumers discover and compare products. But moving from a recommendation to a purchase still often requires switching websites, entering information, selecting delivery options and confirming the transaction.

Agent Checkout aims to bridge that gap. The user's preferred AI selects the product; Agent Checkout prepares the merchant checkout and lets the user review and authorize the purchase.

## Product experience

1. **AI selects an item.** Keep the user's chosen AI and exact product.
2. **Checkout preparation.** Prepare the requested item and identify the merchant's current checkout requirements.
3. **Wallet review.** Present the item, quantity, delivery options and total.
4. **Owner decision.** Ask for missing choices and require explicit approval.
5. **Merchant confirmation.** The intended completed product returns a verified order outcome to the original AI. A pending or unverified transaction must not be called a successful purchase.

## Try the demonstration

This repository contains a standalone, interactive, fictional checkout walkthrough.

- [View the demo source](demo/index.html).
- Download this repository, then open `demo/index.html` in a browser. No installation, account, backend, network requests or API keys are required.
- Choose a delivery option and review the total. Try declining or approving the simulated request.

**Demo boundary:** All products, prices, merchant names and transaction states in the walkthrough are fictional. The demo never contacts a merchant, creates an order, performs biometric verification, stores payment details or charges money.

## Conceptual architecture

```mermaid
flowchart LR
    A[User's AI assistant] --> B[Product handoff]
    B --> C[Checkout preparation]
    C --> D[Owner Wallet]
    D --> E[Authorized merchant payment]
    E --> F[Verified outcome]
    F --> A
```

This diagram describes the intended product experience, not a claim that every stage is already commercially available.

## Development status

Agent Checkout is an engineering prototype targeting a controlled Taiwan pilot. Product handoff, browser-based unpaid checkout preparation, and owner-interaction flows are under development and have been exercised in synthetic integration tests. Live merchant compatibility, qualified payment and independent order confirmation still require acceptance testing. This public demo is separate from the actual engine.

## What is public here?

This repository is deliberately limited to competition-facing product documentation and an independently written offline demonstration. Production code, credentials, deployment settings, private data, internal development history and proprietary automation techniques are excluded.

## 中文簡介

Agent Checkout 的目標是讓使用者不必更換習慣使用的 AI，就能將 AI 找到的指定商品交給結帳工具。系統準備購物流程，將需要使用者決定的配送與交易資訊呈現在 Wallet，最終由使用者確認授權。產品的價值在於減少從推薦到結帳之間的重複操作，同時保留消費者對交易的控制權。

目前為開發原型，並非已開放真實自動付款的商用服務。
