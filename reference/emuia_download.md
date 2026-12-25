# Download Register of Towns, Streets and Addresses for communes

Download Register of Towns, Streets and Addresses for communes

## Usage

``` r
emuia_download(commune = NULL, TERYT = NULL, outdir = ".", unzip = TRUE, ...)
```

## Arguments

- commune:

  commune name in Polish. Check
  [`commune_names()`](https://kadyb.github.io/rgugik/reference/commune_names.md)
  function.

- TERYT:

  county ID (7 characters)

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

a register in SHP format

## Examples

``` r
if (FALSE) { # \dontrun{
emuia_download(commune = "Kotla") # 38 KB
emuia_download(TERYT = c("0203042", "2412032")) # 75 KB
} # }
```
