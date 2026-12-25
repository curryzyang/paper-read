# Route Enumeration and String Removal Search for Integrated Passenger and Parcel Transportation

- 区域：速读区
- 排名：2
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Quang Minh Pham, Van Duc Dao, Quoc Khanh Nguyen
- 机构：Vietnam National University, Hanoi
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39858v1) · [PDF](https://arxiv.org/pdf/2612.39858v1)

## TLDR
The paper proposes an integrated taxi routing method for passenger and parcel requests that enumerates feasible per-taxi routes and selects compatible ones via set packing for exact optimization when tractable, otherwise uses ALNS and string-removal search with route recombination to produce high-benefit feasible plans while allowing idle taxis and unserved requests.

## Abstract
Serving an additional passenger or parcel request can reduce net benefit, so taxis may remain idle and requests may be left unserved. We represent each direct passenger trip as one event, enumerate feasible per-taxi routes when tractable, and select compatible routes through set packing. Complete enumeration and a valid upper bound equal to the best feasible benefit can certify optimality. Otherwise, retained routes support adaptive large neighborhood search (ALNS) and slack induction by string removals (SISR). The heuristic phases modify served requests and route order, recombine archived routes, and periodically reassign fixed routes to taxis. They preserve a feasible incumbent without claiming global optimality.
