# Get the boundaries of administrative units

Get the boundaries of administrative units

## Usage

``` r
borders_get(voivodeship = NULL, county = NULL, commune = NULL, TERYT = NULL)
```

## Arguments

- voivodeship:

  selected voivodeships in Polish. Check
  [`voivodeship_names()`](https://kadyb.github.io/rgugik/reference/voivodeship_names.md)
  function

- county:

  county names in Polish. Check
  [`county_names()`](https://kadyb.github.io/rgugik/reference/county_names.md)
  function

- commune:

  commune names in Polish. Check
  [`commune_names()`](https://kadyb.github.io/rgugik/reference/commune_names.md)
  function

- TERYT:

  voivodeships, counties or communes (2, 4 or 7 characters)

## Value

a sf data.frame (EPSG: 2180)

## Details

If all arguments are NULL (default), the boundary of Poland will be
returned.

## Examples

``` r
if (FALSE) { # \dontrun{
voivodeship_geom = borders_get(voivodeship = "lubuskie") # 494 KB
county_geom = borders_get(county = "Sopot") # 18 KB
commune_geom = borders_get(commune = c("Hel", "Krynica Morska")) # 11 KB
poland_geom = borders_get() # 1124.3 KB
} # }
```
