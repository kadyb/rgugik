# Download State Register of Geographical Names

Download State Register of Geographical Names

## Usage

``` r
geonames_download(type, format = "SHP", outdir = ".", unzip = TRUE, ...)
```

## Arguments

- type:

  names of places ("place") and/or physiographic objects ("object")

- format:

  data format ("GML", "SHP" (default) and/or "XLSX")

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

a selected data type in the specified format

## References

<https://isap.sejm.gov.pl/isap.nsf/download.xsp/WDU20150000219/O/D20150219.pdf>

## Examples

``` r
if (FALSE) { # \dontrun{
geonames_download(type = "place", format = "SHP") # 18.2 MB
} # }
```
