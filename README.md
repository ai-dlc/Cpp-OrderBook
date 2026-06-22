# C++ Order Book (金融取引所 注文板エンジン)

## プロジェクト概要

C++ で実装した金融取引所の注文板（Order Book）エンジン。  
LIMIT/MARKET/STOP の3注文種別と、FIFO・Pro-rata の2マッチングアルゴリズムを実装。  
STLの std::map + std::deque を活用した効率的なPrice-Level管理。

## 技術スタック

- **言語**: C++17
- **ビルド**: CMake
- **データ構造**: std::map（価格ソート）+ std::deque（FIFO キュー）

## アーキテクチャ

```
OrderBook
├── bids: map<double, deque<Order>>  高値優先（rbegin = 最高値）
├── asks: map<double, deque<Order>>  安値優先（begin  = 最低値）
└── stopOrders: deque<Order>

Order
├── Type: BUY / SELL
├── OrderType: MARKET / LIMIT / STOP
└── price, quantity, stopPrice, timestamp (ms epoch), orderId
```

## 核心実装ポイント

### マッチングアルゴリズム
- **FIFO**: 同一価格帯の最古注文から順に約定（時間優先）
- **Pro-rata**: 同一価格帯の注文量に比例して按分配分（出来高比例）

### Stop Order処理
Stop価格がトリガーされると自動でMARKET注文に変換しaddOrder()を再帰実行。

### 価格帯管理
std::mapの昇順特性を利用し、bidsは逆イテレータで最高値、  
asksは順イテレータで最安値に O(log n) アクセス。

## 面接話術

> 「C++のSTL（map + deque）で注文板エンジンを実装しました。  
> FIFOとPro-rataの2つのマッチングアルゴリズムを切り替え可能にし、  
> ストップ注文のトリガー処理も含む本格的な注文板ロジックを設計・実装しています。  
> データ構造の選択根拠として、mapの昇順ソート特性と O(log n) アクセスを活用した点を説明できます。」

## 保留コードファイル一覧

| ファイル | 内容 |
|---|---|
| 01_orderbook.h | Order / OrderBook クラス定義 |
| 02_orderbook.cpp | マッチングロジック実装（FIFO / Pro-rata） |
