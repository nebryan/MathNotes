---
title: "Math 241 Stuff"
description: A comprehensive reference page showcasing various Markdown elements and structures
---

Suppose that an ordinary deck of 52 cards is shuffled and the cards are then turned over one at a time until the first ace appears. Given that the first ace is the 20th card to appear, what is the conditional probability that the 21st card is:

1. ace of spades?
2. two of clubs?

$$ x^2 + 1 $$

<details id="solution">
<summary>Instructor Solution</summary>

<div class="math">
$$
\begin{aligned}
C &= 1+x \\
D &= a
\end{aligned}
$$
</div>

</details>

<script>
document.querySelectorAll("details").forEach(d => {
  d.addEventListener("toggle", () => {
    if (d.open) MathJax.typesetPromise([d]);
  });
});
</script>