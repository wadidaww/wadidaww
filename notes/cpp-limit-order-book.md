# Should a C++ limit order book use a tree or a flat array?

By [Kresna Kirana Kusjantono](https://github.com/wadidaww) · [Order book source](https://github.com/wadidaww/order-book)

If a market trades between 99.00 and 101.00 in one-cent ticks, there are only **201 possible prices**. I can give each one a slot in an array. Change the tick to 0.0001 and the same range needs **20,001 slots per side**, even with just two orders on the book.

That’s the first question I’d ask before choosing a data structure. How many prices could there be, and how many actually have orders?

## How price-time priority works

Suppose these orders arrive in sequence. The buyer is willing to pay up to 100.01. Which seller gets filled first?

| Order | Side | Limit price | Quantity | Result |
| --- | --- | ---: | ---: | --- |
| 1 | Sell | 100.01 | 4 | All 4 stay on the book |
| 2 | Sell | 100.00 | 3 | Sells 3 |
| 3 | Sell | 100.00 | 5 | Sells 3, leaves 2 |
| 4 | Buy | 100.01 | 6 | Buys 6 at 100.00 |

Order 2 wins on price against order 1 and on arrival time against order 3. The buyer gets all six units at the better price. The next buyer still sees two units at 100.00.

## Where the implementations differ

- **[Tree-based OrderBook](https://github.com/wadidaww/order-book/blob/dd9dec8e45554d80fac82c01c323b019b58f53cf/include/orderbook/order_book.hpp#L121-L125)** uses a `std::map` for each side. It stores only occupied price levels. Looking up a particular price takes O(log L) for L active levels. The best price is already at the beginning of the map.
- **[Flat-array PriceCollarOrderBook](https://github.com/wadidaww/order-book/blob/dd9dec8e45554d80fac82c01c323b019b58f53cf/include/orderbook/price_collar_order_book.hpp#L235-L257)** checks the bounds and tick size, then computes `(price - lowerBound) / tickSize`. Finding a known price takes O(1). In this example, 100.00 maps to slot 100 and 100.01 to slot 101.

Now change the last order to buy **eight** units. Both sellers at 100.00 disappear. The array [scans for the next occupied ask](https://github.com/wadidaww/order-book/blob/dd9dec8e45554d80fac82c01c323b019b58f53cf/include/orderbook/price_collar_order_book.hpp#L535-L545). Here it moves one tick. If the only remaining seller were at 101.00, it would cross 100 ticks. That’s why I’d measure the cost of emptying the best level as well as the cost of finding a price.

## Replay the four orders in C++20

Save this as `replay.cpp`. Prices use 10,000 integer units per currency unit, so one cent is 100.

```cpp
#include <iostream>
#include <stdexcept>
#include <orderbook/order_book_impl.hpp>
#include <orderbook/price_collar_order_book.hpp>

using namespace orderbook;

void replay(auto& book) {
    book.setTradeCallback([](const Trade& t) {
        std::cout << "sell #" << t.makerOrderId << " filled " << t.quantity << '\n';
    });
    constexpr Price p = 100 * PRICE_SCALE;
    if (!book.addOrder(1, p + 100, 4, Side::Sell) ||
        !book.addOrder(2, p,       3, Side::Sell) ||
        !book.addOrder(3, p,       5, Side::Sell) ||
        !book.addOrder(4, p + 100, 6, Side::Buy))
        throw std::runtime_error("order rejected");
    std::cout << "left at 100.00: " << book.getVolumeAtPrice(p, Side::Sell) << '\n';
}

int main() {
    OrderBook tree;
    PriceCollarOrderBook array(99 * PRICE_SCALE, 101 * PRICE_SCALE, 100);
    replay(tree);
    replay(array);
}
```

With Git, a C++20 compiler and Boost headers (tested with 1.83), run the example against the same revision I used.

```sh
git clone https://github.com/wadidaww/order-book.git
git -C order-book checkout --detach dd9dec8e45554d80fac82c01c323b019b58f53cf
g++ -std=c++20 -pthread -Iorder-book/include replay.cpp -o replay
./replay
```

Each implementation prints the same three lines.

```text
sell #2 filled 3
sell #3 filled 3
left at 100.00: 2
```

Try changing the buy quantity from 6 to 8. Order 3 should fill all five units, leaving zero at 100.00. For timing experiments, see the [order book benchmarks](https://github.com/wadidaww/order-book#benchmarks).
