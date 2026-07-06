# Codeforces Division Classifier (C++)

## 🚀 Project Description
This repository contains a high-performance C++ solution designed to classify competitive programming contestants into their respective performance divisions based on their numeric matchmaking rating (MMR). 

## ⚙️ Logic and Divisions
The program evaluates the input rating and assigns the user to one of the following official tiers:
* **Division 1:** Rating $\ge$ 1900
* **Division 2:** Rating between 1600 and 1899
* **Division 3:** Rating between 1400 and 1599
* **Division 4:** Rating $\le$ 1399

## ⚡ Performance Optimization
To handle massive competitive programming datasets (large $I/O$ operations), the solution incorporates advanced standard stream optimization:
```cpp
ios_base::sync_with_stdio(false);
cin.tie(nullptr);
