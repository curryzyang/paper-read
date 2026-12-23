# TiaoQi: A Solved Game as Exact Ground Truth for Concept Discovery and Its Validators

- 区域：速读区
- 排名：9
- 匹配度：3.3/10
- 来源：arxiv
- 作者：David Y. Liu
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35534v1) · [PDF](https://arxiv.org/pdf/2612.35534v1)

## TLDR
TiaoQi introduces a strongly solved Chinese-checkers benchmark providing exact ground truth to validate both concept-discovery claims and their validation tests, showing that a standard sparse-autoencoder pipeline recovers a few genuine causal handles on network play while several common validation practices prove unreliable.

## Abstract
Concept-discovery methods return features with names, and the field validates a name against the model, its activations or human labels, never against whether the concept is true. A strongly solved game supplies that ground truth: every position has an exact value, so a claimed concept can be checked against it, and so can the test that validated it. We introduce TiaoQi, a benchmark on Chinese checkers that, to our knowledge, is the first to check every concept claim about a network against exact truth, and the first to use the same truth to grade its own tests, by measuring how often they pass a random direction and how often a passing feature passes again. On it, a standard sparse-autoencoder pipeline returns few but real causal handles on the network's moves: 39-62 features per agent whose overwriting moves the network's play as the concept predicts, where random directions would pass 0-3.8 times under the same rule. The handles fall on the positions of concepts that players of the game name, the features returned for a concept are needed for play as a set, and the count holds across seeds, layers, positions, dictionaries and rule variants. The same truth grades four of the field's validation practices. A control that shuffles the labels passes every dictionary we graded, while a random direction fired at the same rate does not. A pass rule that scores a feature by how it moves the network's value estimate, a common readout, lets 1.8% to 5.5% of random directions through. A single feature's label survives a fresh draw of controls about half the time, so claims belong at the level of counts. What a probe can read from the network and what the network's play uses come apart in both directions.
