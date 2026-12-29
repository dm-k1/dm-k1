### Hi, I'm D.M. Kloppenburg

I'm a Research Master's student in Psychology at the University of Amsterdam. I'm mostly interested in Bayesian statistics, and I like building R tools along the way.

**flatcor: what a default prior should keep flat**

- [flatcor-project](https://github.com/dm-k1/flatcor-project): the project overview. When a default Bayes factor tests one regression coefficient, can the answer depend on how many other predictors are in the model?
- [flatcor](https://github.com/dm-k1/flatcor): R package for objective Bayes factors and estimation in linear regression, with four default priors
- [flatcor-simulation-studies](https://github.com/dm-k1/flatcor-simulation-studies): the validation, six simulation studies of whether each prior works, set up to run with SimScheduler until every result is precise enough

**R tools I built along the way**

- [SimScheduler](https://github.com/dm-k1/SimScheduler): runs a simulation study until every result is precise enough, and keeps all your cores busy
- [cached](https://github.com/dm-k1/cached): runs a slow step once, and again only when its code or data change
- [dmk](https://dm-k1.github.io/dmk/): my personal toolbox: small R functions, and how-tos for packages, simulations and plots

These install from R-universe, for example:

```r
install.packages("SimScheduler", repos = c("https://dm-k1.r-universe.dev", "https://cloud.r-project.org"))
```

**Other projects**

- [PiPS-Happiness](https://github.com/chriskiangala-rgb/PiPS-Happiness): a Shiny app to explore which country characteristics go together with happiness, with moderators, controls and model checks (group project)
- [reprokit](https://dm-k1.github.io/reprokit/): sufficient-statistics kits, so results can be checked without the raw data
- [hc2-inferential-reliability](https://github.com/dm-k1/hc2-inferential-reliability): an HC2-based inferential reliability score for linear regression
- [HPL-exp-vid](https://github.com/dm-k1/HPL-exp-vid): choosing a short video compilation that covers every kind of content in a set of clips (code only)

flatcor and reprokit install from GitHub, for example:

```r
remotes::install_github("dm-k1/flatcor")
```
