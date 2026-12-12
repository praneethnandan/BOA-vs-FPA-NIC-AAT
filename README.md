# BOA vs FPA: Butterfly Optimization versus Flower Pollination

An interactive website for the report **"Butterfly Optimization Algorithm (BOA) versus Flower Pollination Algorithm (FPA): A Comparative Analysis on Benchmark Problems"**, made for the Nature Inspired Computing Alternative Assessment Tool (AAT).

**Live site:** https://praneethnandan.github.io/BOA-vs-FPA-NIC-AAT/

## What is on the site

- **Live simulation.** Watch BOA (butterflies) and FPA (flowers) search the same landscape from identical starting points. Choose Sphere, Rastrigin, Rosenbrock or Ackley, shift the optimum off-centre, change the speed, pause, or start again. A live convergence chart plots both on a log scale.
- **Comparison charts.** Animated bar charts and tables built from the report's results: original functions, shifted optimum, dimensions (5-D and 30-D), switch probability, success rate and runtime. Each table lists paired Wilcoxon p-values and the better algorithm.
- **Algorithm summary.** The update rules for each method and why BOA is sensitive to where the optimum sits.
- **Takeaways and team.** The main conclusions, limits and contributors.
- **Light and dark mode** with a toggle in the header.

## Key findings from the report

| Function (10-D) | BOA median error | FPA median error | Paired p | Better |
|---|---|---|---|---|
| Sphere | 1.774e-09 | 0.01094 | 1.863e-09 | BOA |
| Rastrigin | 34.46 | 16.8 | 0.04265 | FPA |
| Rosenbrock | 8.935 | 46.52 | 8.326e-07 | BOA |
| Ackley | 8.287e-07 | 1.161 | 1.863e-09 | BOA |

- BOA wins three of four functions when the optimum is at the centre. The Rastrigin result is significant at 0.05 but not under the stricter Bonferroni threshold of 0.0125.
- With the optimum shifted off-centre, FPA wins on Sphere, Rastrigin and Ackley.
- FPA wins at 5 dimensions and BOA at 30 on Sphere and Rastrigin.
- **There is no universal winner.** Choose an optimizer by landscape, coordinate origin and evaluation budget, and validate on shifted and scaled instances.

## Experiment setup (from the report)

- 30 candidates, 300 generations, 9,030 function evaluations per run.
- 30 paired runs per function, using the same initial populations for both algorithms.
- 780 optimizer runs in total, including shifted, scalability and parameter sensitivity experiments.
- Metrics: median and mean error, standard deviation, IQR, success rate (final error at most 1e-6), runtime and a paired Wilcoxon signed-rank test.

## A note on the simulator

The in-browser simulator applies the report's update rules to **2-D slices** so the movement is easy to see. It shows a single random run. The comparison charts and tables use the report's **10-D** experiments, so a 2-D run may not match the median results.

## Run locally

No build step or dependencies. Download the repository and open `index.html` in a browser. An internet connection is only needed for the Google Fonts (Fraunces and Karla); the page falls back to system fonts without it.

## Built with

HTML, CSS and JavaScript, with charts and simulation drawn on the HTML canvas.

## Team

| Name | USN | Role |
|---|---|---|
| Praneeth Nandan R | 1BF24AI136 | BOA formulation, benchmark design, implementation and analysis |
| Navami Vinod Patil | 1BF24AI116 | FPA formulation, statistical analysis, visualizations and documentation |

**Course:** Nature Inspired Computing (24AM5PCNIC), Department of Machine Learning, B. M. S. College of Engineering, 5th semester, section C
**Faculty in-charge:** Prof. Varsha R
**Date:** 12 December 2026

## References

1. S. Arora and S. Singh, "Butterfly optimization algorithm: a novel approach for global optimization," *Soft Computing*, 23, 715-734, 2019.
2. X.-S. Yang, "Flower pollination algorithm for global optimization," *Unconventional Computation and Natural Computation*, LNCS 7445, 240-249, 2012.
3. F. Wilcoxon, "Individual comparisons by ranking methods," *Biometrics Bulletin*, 1(6), 80-83, 1945.
4. M. Jamil and X.-S. Yang, "A literature survey of benchmark functions for global optimisation problems," *IJMMNO*, 4(2), 150-194, 2013.
5. D. H. Wolpert and W. G. Macready, "No free lunch theorems for optimization," *IEEE Transactions on Evolutionary Computation*, 1(1), 67-82, 1997.
