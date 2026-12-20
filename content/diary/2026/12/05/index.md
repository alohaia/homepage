---
title: 2026-12-05 R 中要求用户输入确认
date: 2026-12-05T11:58:02+08:00
lastmod: 2026-12-05T12:03:07+08:00
comments: true
---

<!--more-->

标准做法是使用 `utils::askYesNo()`：

```r
force <- utils::askYesNo(
    msg = sprintf("File '%s' already exists, force overwriting?", filename),
    default = FALSE
)

if (force) {
    overwrite <- TRUE
} else {
    message("Writing canceled by user")
    return(invisible(FALSE))
}
```


但是在非交互环境下（比如直接在终端运行 `./main.R`），`askYesNo()` 会退化到默认值。使用 `readLines()` 可以避免：


```r
force <- ""
while (force == "" || !(force %in% c("yes", "no", "y", "n"))) {
    cat(sprintf("File '%s' already exists, force overwriting? (y/n) ", filename))
    force <- tolower(readLines("stdin", n = 1))  # read 1 line from stdin
}
if (force %in% c("y", "yes")) {
    overwrite <- TRUE
} else {
    message("Writing canceled by user")
    return(invisible(FALSE))
}

```
