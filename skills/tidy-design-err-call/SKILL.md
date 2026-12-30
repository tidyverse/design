---
name: 'tidy-design-err-call'
description: 'Apply the Tidyverse design guidance on Error call {#sec-err-call} when designing, implementing, or reviewing R package APIs.'
---

# Error call {#sec-err-call}

Source chapter: `err-call.qmd` in the Tidy design principles book.


```{r}
#| include = FALSE
source("common.R")
```

Don't display the call when generating an error message.
Either use `stop(call. = FALSE)` or `rlang::abort()` to avoid it.

Why not?
Typically doesn't display enough information to find the source of the call (since most errors are not from top-level function calls), and you can expect the most people to either use RStudio, or know how to call `traceback()`.
