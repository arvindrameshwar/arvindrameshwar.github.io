---
layout: page
title: Priv-2026
permalink: /2026-Jul-Priv
---

## EE6180: Data Privacy (Jul.--Nov. 2026)

**Instructor**: [Arvind Rameshwar](arvindrameshwar.github.io)

**Time and Location**: Mondays (14:00--15:15 hours), Tuesdays (15:30--16:45 hours), and (infrequent) special sessions on Thursdays (17:00--17:50 hours)
                       at ESB-350. The first class is on Monday, 27 July 2026.
                       
**Office Hours**: Thursdays (15:00--16:00 hours); do send me an email in advance

### Course Description

In this course, we shall study algorithms for provably protecting the privacy of individuals participating in data mining tasks (think: the potentially sensitive information mined from you when you visit websites, or when you visit your doctor, or when you provide details during a population census). The course assumes significance in the face of the now-well-known GDPR law (of the EU) and the CCPA and HIPAA regulations (of the USA), and the DPDP Act, which is soon to come into effect in India. Trained privacy engineers/data scientists will hence be sought after; the tools introduced in this course are towards this end.

In particular, this edition of the course will focus on differential privacy (DP) -- the "gold standard" for measuring privacy guarantees. The course will be organized around the following five (unequal) parts:

1. **Attacks on privacy**: How can one extract sensitive information from aggregate queries?
2. **DP and its properties**: What is DP and how do we realize it (more or less universally) for any statistics release task?
3. **Specialized DP mechanisms for statistics release**: Given information on the statistic of interest to be released, can we design fine-tuned private algorithms that allow accurate statistic reconstruction?
4. **Introduction to private ML**: Is there a general approach for augmenting common steps in machine learning tasks with privacy-preserving measures?
5. **DP in practice**: Where has DP been employed in the real world by governments/big tech firms and what are the technical challenges involved?

### Prerequisites

Comfort with basic linear algebra and probability, in addition to familiarity with understanding and writing mathematical proofs.

### Tentative List of Topics

Re-identification and reconstruction attacks, privacy heuristics (k-anonymity and $\ell$-diversity), DP definition and properties (composition, group privacy, post-processing), approximate DP, Laplace and Gaussian mechanisms, exponential mechanism, binary tree mechanism, sparse-vector/AboveThreshold technique, private empirical risk minimization and private gradient descent, DP for real-world data mining tasks, local DP, post-processing for consistency

### Grading

There will be three examinations: two midterms and a final, and a collection of take-home assignments. The exams will closely follow the course material, and the take-home assignments are meant to supplement and extend the lectures.

* Midterms: 50% (25% each)
* Project presentation: 40%
* Class participation: 10%

### Schedule

Handwritten lecture notes will be made available at the end of every module.

1. [Introduction to privacy concerns in statistics release; privacy attacks]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l1-l2-attacks1-2.pdf) (27/7), (29/7)
2. [Heuristic anonymity notions; DP definition]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l3-heuristic-privacy-notions-dp.pdf) (3/8), (4/8)
3. [The Laplace mechanism]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l4-dp-contd.pdf) (10/8)
4. [DP properties]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l5-dp-properties.pdf) (11/8)
5. [Approximate DP - I]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l6-approx-dp.pdf); [Approximate DP - Contd]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l7-approx-dp-2.pdf) (17/8), (18/8)
6. [Advanced composition theorem]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l7-approx-dp-2-full-proof-adv-comp.pdf) (24/8)
7. [Exponential mechanism]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l8-exp-mechanism.pdf) (31/8)
8. [Binary tree mechanism for CDF release]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l9-binary-tree.pdf) (1/9)
9. [AboveThreshold mechanism for online threshold queries]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l10-sparse-vector.pdf) (24/9), (29/9)
10. [DP ERM]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l11-private-ERM.pdf) (5/10)
11. [DP SGD]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l12-private-SGD.pdf) (6/10), (13/10)
12. [DP in practice: RAPPOR]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l16-dp-practice-1.pdf) (13/10), (19/10)
13. [DP in practice: Communication-efficient LDP]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l17-dp-practice-2.pdf) (19/10)
14. [DP in practice: Consistent post-processing]({{ site.baseurl }}/2026-Jul-Priv/Sp-2026-l18-dp-practice-3.pdf) (26/10)

### Selected Useful Online Courses and References

#### Courses

1. Prof. Adam Smith's course at Boston University: [Privacy in Statistics and Machine Learning, Spring 2025](https://dpcourse.github.io/2025-spring/schedule.html)
2. Prof. Raef Bassily's course at Ohio State University: [CSE 5479: Privacy-Preserving Machine Learning, Fall 2018](https://sites.google.com/view/rbassily/teaching/previous-classes/privacy-preserving-machine-learning-cse5479-fall-2018)
3. Prof. Gautham Kamath's course at the University of Waterloo: [CSE 860: Algorithms for Private Data Analysis, Fall 2020](http://www.gautamkamath.com/CS860-fa2020.html)

#### Textbooks

1. C. Dwork and A. Roth, [The Algorithmic Foundations of Differential Privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf), Foundations and Trends in Theoretical Computer Science, Vol. 9, Nos. 3–4 (2014), 211–407, 2006.
2. S. Vadhan, [The Complexity of Differential Privacy](https://privacytools.seas.harvard.edu/sites/g/files/omnuum6656/files/privacytools/files/complexityprivacy_1.pdf), Lindell, Y. (eds) Tutorials on the Foundations of Cryptography, Information Security and Cryptography, Springer, Cham, 2017.
3. [Differential Privacy in Artificial Intelligence: From, Theory to Practice](https://www.emerald.com/books/oa-edited-volume/20854/Differential-Privacy-in-Artificial), Edited by: Ferdinando Fioretto, Pascal Van Hentenryck, Emerald Publishing Limited, 2025.
4. J. P. Near and C. Abuah, [Programming Differential Privacy](https://programming-dp.com/), Vol. 1, 2021.
