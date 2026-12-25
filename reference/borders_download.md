# Download State Register of Borders

Download State Register of Borders

## Usage

``` r
borders_download(type, outdir = ".", unzip = TRUE, ...)
```

## Arguments

- type:

  "administrative units", "special units" or "addresses"

- outdir:

  (optional) name of the output directory; by default, files are saved
  in the working directory

- unzip:

  TRUE (default) or FALSE, when TRUE the downloaded archive will be
  extracted and removed

- ...:

  additional argument for
  [`utils::download.file()`](https://rdrr.io/r/utils/download.file.html)

## Value

a selected data type in SHP format

## Examples

``` r
if (FALSE) { # \dontrun{
borders_download("administrative units") # 366 MB
} # }
```
