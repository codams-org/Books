# Books

A curated, annotated reading list for software engineers: code quality, systems, Python, machine learning, and trading/quant.

Each entry says who the book is for, why it is worth your time, and where to start if you won't read it cover to cover.

**Contents:** [Learning paths](#learning-paths) · [Software engineering](#software-engineering) · [Python](#python) · [Machine learning](#machine-learning) · [Trading](#trading) · [Free resources](#free-resources) · [Contributing](#contributing)

**Levels:** 🟢 beginner · 🟡 intermediate · 🔴 advanced

## Learning paths

| Goal | Read in this order |
| --- | --- |
| Stronger software engineer | Clean Code → Working Effectively with Legacy Code → Designing Data-Intensive Applications |
| Interview preparation | Cracking the Coding Interview → Designing Data-Intensive Applications |
| Python mastery | Fluent Python → High Performance Python, with Python Cookbook as a reference |
| ML foundations | Deep Learning with Python → The Elements of Statistical Learning → Deep Learning |
| Algorithmic trading | Trading and Exchanges → Successful Algorithmic Trading → Algorithmic Trading (Chan) |
| Long-term investing | Varsity: Fundamental Analysis → The Intelligent Investor → Value Investing and Behavioral Finance |

## Software engineering

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Clean Code](./Software-Engineering/clean-code-robert-martin.pdf), Robert C. Martin | 🟢 | Builds the habit of writing code for the next reader. Some advice is debated, so treat it as guidance, not law. | Ch. 2–3 (names, functions), 9 (unit tests) |
| [Working Effectively with Legacy Code](./Software-Engineering/working-effectively-with-legacy-code-michael-feathers.pdf), Michael C. Feathers | 🟡 | Shows how to get untested code under test so you can change it safely. | Ch. 4 (seams), 6, then 25 as a catalogue |
| [Designing Data-Intensive Applications](./Software-Engineering/designing-data-intensive-applications-martin-kleppmann.pdf), Martin Kleppmann | 🟡 | The clearest explanation of the trade-offs behind databases and distributed systems. Know basic SQL first. | Ch. 3 (storage), 5 (replication), 7 (transactions), 9 (consensus) |
| [Cracking the Coding Interview, 6th ed.](./Software-Engineering/cracking-the-coding-interview-6th-edition-gayle-mcdowell.pdf), Gayle Laakmann McDowell | 🟢 | 189 problems with worked solutions. Attempt each one before reading its answer. | Big O, then the technical question chapters |

**Newer editions:** *Clean Code* (2nd, 2025) and *Designing Data-Intensive Applications* (2nd, 2026, with Chris Riccomini). Chapter numbers above refer to the first editions.

## Python

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Fluent Python](./Python/fluent-python-1st-edition-luciano-ramalho.pdf), Luciano Ramalho | 🟡 | Takes you from working Python to idiomatic Python. Be comfortable with the basics first. | Ch. 1 (data model), 5 and 7 (functions, decorators), 14 (iterators) |
| [Python Cookbook, 3rd ed.](./Python/python-cookbook-3rd-edition-beazley-jones.pdf), David Beazley and Brian K. Jones | 🟡 | Short recipes for real problems. From 2013, so check for newer standard-library options. | Ch. 4 (iterators), 7–8 (functions, classes) |
| [High Performance Python, 3rd ed.](./Python/high-performance-python-3rd-edition-gorelick-ozsvald.pdf), Micha Gorelick and Ian Ozsvald | 🔴 | Teaches you to measure first, then choose the right speed-up. | Ch. 2 (profiling), 6 (vectors), 7 (Pandas, Dask, Polars), 10 (multiprocessing) |

**Newer edition:** [*Fluent Python*, 2nd ed.](https://www.fluentpython.com/) (2022) covers modern typing and async.

## Machine learning

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Deep Learning with Python](./Machine-Learning/deep-learning-with-python-1st-edition-francois-chollet.pdf), François Chollet | 🟢 | Hands-on and light on maths. The best first book here if you can already program. | Ch. 1–4, then 5 (vision) or 6 (text) |
| [The Elements of Statistical Learning, 2nd ed.](./Machine-Learning/elements-of-statistical-learning-2nd-edition-hastie-tibshirani-friedman.pdf), Hastie, Tibshirani, Friedman | 🔴 | The reference for classical ML. Needs linear algebra and probability. Also [free from the authors](https://hastie.su.domains/ElemStatLearn/). | Ch. 2–3, 7 (model assessment), 10 (boosting), 15 (random forests) |
| [Deep Learning](./Machine-Learning/deep-learning-goodfellow-bengio-courville.pdf), Goodfellow, Bengio, Courville | 🔴 | The theory behind neural networks. Predates transformers. Also [free to read online](https://www.deeplearningbook.org/). | Ch. 6 (feedforward nets), 7 (regularisation), 8 (optimisation) |

**Newer edition:** [*Deep Learning with Python*, 3rd ed.](https://deeplearningwithpython.io/) (2025, with Matthew Watson). Prefer it for code you intend to run.

## Trading

> For education only. Nothing here is financial advice, and trading can lose you money.

### Quant and algorithmic

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Trading and Exchanges](./Trading/Quant-and-Algorithmic/trading-and-exchanges-larry-harris.pdf), Larry Harris | 🟡 | Explains how markets work and who is on the other side of your trade. | Ch. 4–6 (orders, market structure), 14 (spreads), 21 (transaction costs) |
| [Successful Algorithmic Trading](./Trading/Quant-and-Algorithmic/successful-algorithmic-trading-quantstart.pdf), Michael Halls-Moore (QuantStart) | 🟡 | Builds a Python backtesting and execution engine step by step. | Ch. 3 (backtesting), 13 (risk), 14 (event-driven engine) |
| [Algorithmic Trading: Winning Strategies and Their Rationale](./Trading/Quant-and-Algorithmic/algorithmic-trading-winning-strategies-ernie-chan.pdf), Ernie Chan | 🟡 | Explains why a strategy should work, not only its rules. | Ch. 1 (backtesting), 2 (mean reversion), 8 (risk) |
| [Algorithmic Trading with Interactive Brokers](./Trading/Quant-and-Algorithmic/algorithmic-trading-with-interactive-brokers-matthew-scarpino.pdf), Matthew Scarpino | 🟡 | Practical guide to the TWS API in Python and C++. | Ch. 6–8 (API classes, orders, market data) |
| [Applied Quantitative Methods for Trading and Investment](./Trading/Quant-and-Algorithmic/applied-quantitative-methods-dunis-laws-naim.pdf), Dunis, Laws, Naïm (eds.) | 🔴 | Applied studies in cointegration, volatility and forecasting. Needs econometrics. | Ch. 2 (cointegration), 4 (currency volatility) |
| [Algorithmic Trading System: Architecture Design Document](./Trading/Quant-and-Algorithmic/algorithmic-trading-system-architecture-stuart-reid.pdf), Stuart Gordon Reid | 🟡 | A 45-page worked example of designing a trading system's architecture. | Read in full |
| [How to Design a Trading System](./Trading/Quant-and-Algorithmic/how-to-design-a-trading-system-prodigaltrader.jpg), ProdigalTrader | 🟢 | One-page checklist (image) from trading style and entry rules to backtesting and journaling. | Read in full |

### Technical analysis

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Technical Analysis: The Complete Resource, 2nd ed.](./Trading/Technical-Analysis/technical-analysis-complete-resource-2nd-edition-kirkpatrick-dahlquist.pdf), Kirkpatrick and Dahlquist | 🟡 | Broad reference that also covers the case against technical analysis. A 3rd edition came out in 2015. | Ch. 4 (the controversy), 12–14 (trends, stops, moving averages) |
| [Trading Price Action Trends](./Trading/Technical-Analysis/trading-price-action-trends-al-brooks.pdf), Al Brooks | 🔴 | Dense bar-by-bar chart reading. Learn chart basics first. | Part I (price action), ch. 19 (trend strength) |
| [Trading Price Action Trading Ranges](./Trading/Technical-Analysis/trading-price-action-trading-ranges-al-brooks.pdf), Al Brooks | 🔴 | Companion to *Trends*, covering breakouts, support and resistance. | Part I (breakouts) |
| [Trade Like a Pro](./Trading/Technical-Analysis/trade-like-a-pro.pdf), Noble DraKoln | 🟡 | Combines futures, options and spot positions to manage risk. | Ch. 2 (markets and margin), 3 (trading essentials) |
| [Fibonacci Ratios with Pattern Recognition](./Trading/Technical-Analysis/fibonacci-ratios-with-pattern-recognition-larry-pesavento.pdf), Larry Pesavento | 🟡 | Introduces ratio-based patterns. Evidence for them is weak, so backtest before relying on them. | Skim for the patterns |
| [Multi Time Frame Analysis](./Trading/Technical-Analysis/multi-time-frame-analysis-prodigaltrader.pdf), ProdigalTrader | 🟡 | Four-page note on picking position trades whose indicators agree on monthly, weekly and daily charts. | Read in full |

### Options

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [The Bible of Options Strategies, 1st ed.](./Trading/Options/bible-of-options-strategies-1st-edition-guy-cohen.pdf), Guy Cohen | 🟢 | Look-up reference for each strategy. A 2nd edition came out in 2015. | Ch. 1 (basic strategies), 3 (vertical spreads) |
| [The Option Trader Handbook](./Trading/Options/option-trader-handbook-jabbour-budwick.pdf), Jabbour and Budwick | 🟡 | Focuses on adjusting a trade after it moves against you. | Ch. 1 (risk management), 6 (spreads) |

### Investing

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Varsity: Fundamental Analysis](./Trading/Investing/zerodha-varsity-module-3-fundamental-analysis.pdf), Zerodha | 🟢 | Plain-language guide to reading Indian company accounts. Also [free online](https://zerodha.com/varsity/). | From chapter 1 |
| [The Intelligent Investor](./Trading/Investing/intelligent-investor-benjamin-graham.pdf), Benjamin Graham | 🟢 | The classic on margin of safety and temperament. A 3rd edition with new Jason Zweig commentary came out in 2024. | Ch. 8 (market fluctuations), 20 (margin of safety) |
| [Value Investing and Behavioral Finance](./Trading/Investing/value-investing-and-behavioral-finance-parag-parikh.pdf), Parag Parikh | 🟢 | Investor psychology with Indian market examples. | Ch. 2–4 (biases, contrarian investing), 11 (bubbles) |
| [Share Market ke Success Mantra (Hindi)](./Trading/Investing/share-market-ke-success-mantra-hindi-saurabh-mukherjea.pdf), Saurabh Mukherjea | 🟢 | Lessons from Indian market professionals, in Hindi. | From the introduction |
| [India: The Global Economy's New Powerhouse](./Trading/Investing/india-global-economy-powerhouse-moneycontrol.pdf), Moneycontrol | 🟢 | Short, optimistic overview of India's growth story. Useful as background, not as stock analysis. | Executive summary |

### Psychology

| Book | Level | Why read it | Start with |
| --- | --- | --- | --- |
| [Trading in the Zone](./Trading/Psychology/trading-in-the-zone-mark-douglas.pdf), Mark Douglas | 🟢 | Makes the case for thinking in probabilities instead of predictions. | Ch. 7 (thinking in probabilities), 11 |
| [Mental Fitness for Traders](./Trading/Psychology/mental-fitness-for-traders-norman-hallett.pdf), Norman Hallett | 🟢 | Short read on discipline for futures traders. | Read in full |
| [How I Think While Trading](./Trading/Psychology/how-i-think-while-trading-jyoti-bansal.pdf), Jyoti Bansal | 🟢 | Short account of one trader's thought process. | Read in full |
| [The Psychology of Algorithmic Trading](./Trading/Psychology/psychology-of-algorithmic-trading-vinay-vasudeo.pdf), Vinay Vasudeo | 🟢 | Five-page article on the mindset for building, optimising and live trading a system. | Read in full |

### W. D. Gann

Read these as market history. Gann's forecasting claims are not well supported by evidence.

- [Truth of the Stock Tape](./Trading/Gann/truth-of-the-stock-tape-wd-gann.pdf) (1923)
- [Speculation: A Profitable Profession](./Trading/Gann/speculation-a-profitable-profession-wd-gann.pdf)
- [The Basis of My Forecasting Method](./Trading/Gann/basis-of-my-forecasting-method-wd-gann.pdf)
- [Why Money Is Lost and How to Make Profits](./Trading/Gann/why-money-is-lost-wd-gann.pdf)
- [The Magic Word](./Trading/Gann/magic-word-wd-gann.pdf) (Bible study rather than trading)

## Free resources

These fill gaps in the shelf, and all are free from their authors or publishers.

| Topic | Resource |
| --- | --- |
| Operating systems | [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| Networking | [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) |
| Databases | [Use The Index, Luke](https://use-the-index-luke.com/) |
| Testing | [Test-Driven Development with Python](https://www.obeythetestinggoat.com/) |
| Engineering practice | [Software Engineering at Google](https://abseil.io/resources/swe-book) |
| Reliability | [Google SRE books](https://sre.google/books/) |
| Statistics and ML | [An Introduction to Statistical Learning](https://www.statlearning.com/) (gentler than *Elements*) |
| Modern deep learning | [Understanding Deep Learning](https://udlbook.github.io/udlbook/) |

## Contributing

Suggestions are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the entry format.

## License

The original text in this repository is licensed under [CC BY 4.0](./LICENSE.md). The books are not covered by that license and belong to their respective copyright holders. If a file should not be here, please open an issue and it will be reviewed.

If this list helps you, consider giving it a :star:.
