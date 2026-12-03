# Task-01: Paper Reading and Summary

**Name:** Md. Tuhin Ahammed  
**Student ID:** 2567CSE01267  
**Research Group:** Algorithm Optimization  
**Submission Date:** 26 November 2026

## Paper Details

- **Title:** An Empirical Evaluation of BMSSP and Dijkstra's Algorithm for the Lightning Network
- **URL:** https://arxiv.org/abs/2509.13448

## Summary

**Main Problem:** This work checks which algorithm is faster: BMSSP or Dijkstra. Both are used to find the shortest path in the Bitcoin Lightning Network.

**Method:** Both algorithms were made using Rust. Five Lightning Network data sets from 2019 to 2023 were used. Each data set was tested with 100 random starting points.

**Results:** Dijkstra was faster than BMSSP in all tests. BMSSP should be faster in theory, but it was slower in practice. This is because BMSSP is new and not fully improved yet. It also has some extra work, like recursion.


## My Review

**What I Liked:** I liked that the authors tested the algorithms using real Lightning Network data. They also told the truth about their results. BMSSP is better in theory, but Dijkstra is faster in real life.

**Weaknesses:** One weakness is that Dijkstra is an old and well-improved algorithm, but BMSSP is still new. BMSSP also takes more time because of too many recursive calls. In the future, these calls can be improved to make BMSSP faster.

**How It Helps My Topic:** This paper helped me understand my topic better. It shows that an algorithm is not always fast just because it is good in theory. We also need to reduce extra work and improve the code to make it faster in real life.