# A Paraconsistent Logic of Contexts for Feed-forward Neural Networks: a Kochen-Specker Analogue of Layerwise Representation and Reconciliation

- 区域：速读区
- 排名：4
- 匹配度：3.9/10
- 来源：arxiv
- 作者：David Windridge
- 机构：Middlesex University London
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47385v1) · [PDF](https://arxiv.org/pdf/2612.47385v1)

## TLDR
The paper shows that feed-forward neural networks can be understood through the contextual, paraconsistent logic of a sheaf topos—where early layers evaluate overlapping local constraints that need not be jointly satisfiable and later layers reconcile them—using a ReLU classifier that implicitly encodes the Kochen–Specker paradox as an exemplar and generalizing this to a universal presheaf-based truth-value theory in which refutation weakens with network depth.

## Abstract
We show that the internal logic of a sheaf topos can be constituted as a natural, layerwise, general logic for classical feed-forward networks in which early layers evaluate overlapping contexts with unique local constraints that need not be jointly satisfiable. Later layers act to reconcile these contexts to the extent that the discrimination problem requires it. Our exemplar paradigm is a classical ReLU classifier that represents a zero-loss solution of a simple binary problem whose weights implicitly encode the 18-vector quantum mechanical Kochen-Specker set of Cabello et al. Treating this network via quantum sheaf theory, with step activations the network's output condition demands a global section of a presheaf that has none, and so no real input is passed; with ReLU activations the network demands only a compatible family of local distributions, with the positive class a global section in full agreement.
  This finding generalizes; every layered feed-forward network, with any activation, defines a presheaf of local constraints whose global sections are the inputs meeting a given output condition, and we provide a universal truth-value theorem of which the KS result is an instance. Each assignment of unit values thus has a truth value whose Heyting negation expresses undecidability and whose co-Heyting negation is paraconsistent, serving to locate conflicting contexts while preserving useful inference. We demonstrate, for continuous networks, that the properties expressible at successive layers form a decreasing chain of sublogics, in which refutation necessarily weakens with depth. We evaluate this for a simple case, finding that training forces the activation contexts of same-class inputs to converge with depth, whereas without training they diverge. We discuss the consequences of this perspectival shift for verification, abstention and explanation.
