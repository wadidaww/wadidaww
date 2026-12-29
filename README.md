# Kresna Kirana Kusjantono · C++ Software Engineer

Hi, I’m Kresna (`wadidaww`) 👋 I build **MLIR-based AI compilers** at Huawei Hong Kong Research Center. I spend my spare time on **low-latency trading systems** and competitive programming. I’ve coached olympiad students and won silver at ICPC Asia Jakarta 2022 🥈

[Engineering portfolio](https://kresna.creactivate.dev/) · [Projects](#software-projects) · [Brag shelf](#brag-shelf) · [Get in touch](#get-in-touch)

## AI compilers for Huawei Ascend NPUs

I work on **AscendNPU-IR** and **Triton-Ascend**. I design MLIR dialects and compiler passes that turn high-level kernels into instructions for Ascend neural processing units. I also profile how those kernels move data between cores.

One of my favorite wins was [redesigning a compiler optimization pass](https://kresna.creactivate.dev/#experience). I changed its algorithm from O(n⁵) to O(n), cutting the time spent in that pass by **99.9%**.

## Software projects

### Low-latency trading systems

**[C++20 limit order book](https://github.com/wadidaww/order-book)** · [Benchmarks](https://github.com/wadidaww/order-book#benchmarks)

Which sell order gets filled first? [Compare a tree and a flat array in C++](notes/cpp-limit-order-book.md) by replaying four orders through both matching engines. The walkthrough also shows how tick size changes the number of slots the array needs.

- **[FIX protocol engine](https://github.com/wadidaww/FIX-Protocol)** — A C++23 implementation of the Financial Information Exchange protocol. The [FIX benchmarks](https://github.com/wadidaww/FIX-Protocol/blob/main/docs/benchmarks.md) isolate parsing, serialization and in-memory session costs.
- **[Algorithmic trading in C++](https://github.com/wadidaww/automated-trading-cpp)** — A Futu OpenAPI starter project that takes market data through signal generation, risk checks and execution.
- **[Python trading system](https://kresna.creactivate.dev/#projects)** — Open **Trading Systems** in my portfolio for the backtesting and paper trading setup behind `automated-trading-py` (private).

### C++ and competitive programming

- **[C++ algorithm cheatsheet](https://github.com/wadidaww/algorithm-cheatsheet)** — Contest templates for graph algorithms and string matching, including [Aho–Corasick](https://github.com/wadidaww/algorithm-cheatsheet/blob/main/Template/ahoCorasick.cpp). For when my brain forgets the basics.
- **[Asynchronous programming in C++](https://github.com/wadidaww/learn-cpp)** — Try this [promise and future example](https://github.com/wadidaww/learn-cpp/blob/master/src/future_promise_example.cpp) to pass a result from a worker thread back to the main thread.

### AI tooling and backend development

- **[AscendNPU-IR skills](https://github.com/wadidaww/ascendnpu-ir-skills)** and **[AI coding agent](https://github.com/wadidaww/coding-agent)** — Early experiments with compiler tooling and coding assistants.
- **[Python FastAPI backend template](https://github.com/wadidaww/backend-template-repository)** — A starting point with PostgreSQL, async SQLAlchemy, Redis and Celery. Because starting from scratch every time is a drag.

## Brag shelf

If we’ve ever been stuck on the same contest problem, come say hi 👋 I’m finally ready to hear how you solved it.

- **Future Stars of Huawei Compiler Technologies Laboratory Employee Award — Leibniz 2025**
- **ICPC Silver Medalist** — Asia Jakarta 2022
- **Gold Medalist** — Open KSN/OSN Computer Indonesia 2021
- **Champion** — COMPFEST 14 Senior National Competitive Programming 2022
- **7th Place** — Codegoda by Agoda 2022 (49,466 participants from 66 countries)
- **7th Place** — Shopee Code League in Asia 2021. *Seventh twice. I swear I didn’t hardcode it.*
- **Top 0.04% globally** on LeetCode (`kresna`)
- Coached students to **IOI 2022 Silver**, **APIO Bronze**, and multiple national medals

## Languages and tools

Before compilers, I built full-stack apps with Python, React and TypeScript and made indie games 🎮 I still make time for distributed systems, applied AI and weird side projects.

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)

## Get in touch

Got a compiler puzzle, a benchmark that surprised you or a bug that won’t die? [Email me](mailto:kresnakiranakusjantono@gmail.com) or say hi on LinkedIn.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kresna-kirana-kusjantono/)
[![Codeforces](https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/profile/kresna)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/kresna/)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kresnakiranakusjantono@gmail.com)

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=wadidaww&show_icons=true&theme=radical&hide_border=true" alt="Kresna’s GitHub stats" width="48%" />
  <img src="https://streak-stats.demolab.com/?user=wadidaww&theme=radical&hide_border=true" alt="Kresna’s GitHub contribution streak" width="48%" />
</p>

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=wadidaww&layout=compact&theme=radical&hide_border=true" alt="Most used languages in Kresna’s public repositories" width="60%" />
</p>

<p align="center">
  <img src="https://kresna.creactivate.dev/api/counter?key=github&type=badge&label=hi%20there!" alt="Hi there!">
</p>

---

*Let's make something people actually want to use.*
