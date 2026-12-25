# Download Real Estate Price Registry for counties

Download Real Estate Price Registry for counties

## Usage

``` r
rcn_download(county = NULL, TERYT = NULL, outdir = ".", unzip = TRUE, ...)
```

## Arguments

- county:

  county name in Polish. Check
  [`county_names()`](https://kadyb.github.io/rgugik/reference/county_names.md)
  function.

- TERYT:

  county ID (4 characters)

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

a Geopackage file containing three layers (premises, buildings, parcels)

## Examples

``` r
if (FALSE) { # \dontrun{
rcn_download(county = "hajnowski") # 2.4 MB
rcn_download(TERYT = "2005") # 2.4 MB
} # }
```
