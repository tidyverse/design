---
name: 'tidy-design-out-vectorisation'
description: 'Apply the Tidyverse design guidance on Vectorisation {#sec-out-vectorisation} when designing, implementing, or reviewing R package APIs.'
---

# Vectorisation {#sec-out-vectorisation}

Source chapter: `out-vectorisation.qmd` in the Tidy design principles book.


```{r}
#| include = FALSE
source("common.R")
```

Vectorisation has two meanings: it can refer to either the interface of a function, or its implementation.
We can make a precise statement about what a vectorised interface is.
A function, `f`, is vectorised over a vector argument, `x`, iff `f(x)[[i]]` equals `f(x[[i]])`, i.e. we can exchange the order of subsetting and function application.
This generalises naturally to more arguments: we say `f` is vectorised over `x` and `y` if `f(x[[i]], y[[i]])` equals `f(x, y)[[i]]`.
A function can have some arguments that are vectorised and some that are not, `f(x, ...)[[i]]` equals `f(x[[i]], ...)`.

It is harder to define vectorised implementation.
It's necessary for a function with a vectorised implementation to have a vectorised interface, but it also must possess the property of computational efficiency.
It's hard to make this precise, but generally it means that if there is an explicit loop, that loop is written in C or C++, not in a R.
