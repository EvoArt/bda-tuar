# Bayesian Data Analysis in Tuar

Examples from the third edition of *Bayesian Data Analysis* (Gelman, Carlin, Stern, Dunson, Vehtari and Rubin) as notebooks in [Tuar](https://github.com/EvoArt/Tuar), a programming language for statistics.

**[Read the notebooks](https://evoart.github.io/bda-tuar/)**

There are 10 notebooks, on examples from chapters 2, 3, 5 to 7, 11, 12, 14, 21 and 22. For the explanation, read the book, which its authors have made [free to read](https://sites.stat.columbia.edu/gelman/book/).

## Running them

Build Tuar as described in [its README](https://github.com/EvoArt/Tuar), then open a notebook in the browser:

```sh
tuar notebook notebooks/05_eight_schools.tuar
```

A notebook is a plain text file. Changing a cell reruns the cells that depend on it. To make the web pages again:

```sh
tuar export -o docs --title "Bayesian Data Analysis in Tuar" index.md notebooks/*.tuar
```

There is nothing else to install.

## See also

- Aki Vehtari's [course](https://avehtari.github.io/BDA_course_Aalto/), and the demos that go with it in [R](https://github.com/avehtari/BDA_R_demos) and [Python](https://github.com/avehtari/BDA_py_demos)
- [Statistical Rethinking in Tuar](https://github.com/EvoArt/statistical-rethinking-tuar)

## Licence

The notebooks are under the MIT licence. The data come from [BDA_R_demos](https://github.com/avehtari/BDA_R_demos) and, for `kidiq.csv`, `mixture.csv` and the reference values in 2 of the notebooks, from [posteriordb](https://github.com/stan-dev/posteriordb). Both are under the BSD 3-clause licence, copies of which are in `data/`. I converted some of the files to CSV and did not change any values.
