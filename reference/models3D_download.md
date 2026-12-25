# Download 3D models of buildings for counties

Download 3D models of buildings for counties

## Usage

``` r
models3D_download(
  county = NULL,
  TERYT = NULL,
  LOD = "LOD1",
  outdir = ".",
  unzip = TRUE,
  ...
)
```

## Arguments

- county:

  county name in Polish. Check
  [`county_names()`](https://kadyb.github.io/rgugik/reference/county_names.md)
  function.

- TERYT:

  county ID (4 characters)

- LOD:

  level of detail for building models ("LOD1" or "LOD2"). "LOD1" is
  default. "LOD2" is only available for ten voivodeships (TERC: "04",
  "06", "12", "14", "16", "18", "20", "24", "26", "28"). Check
  [`voivodeship_names()`](https://kadyb.github.io/rgugik/reference/voivodeship_names.md)
  function.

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

models of buildings in Geography Markup Language format (.GML)

## Examples

``` r
if (FALSE) { # \dontrun{
models3D_download(TERYT = c("2476", "2264")) # 3.6 MB
models3D_download(county = "sejneński", LOD = "LOD2") # 7.0 MB
} # }
```
