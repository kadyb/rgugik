# Get metadata and links to available orthoimages

Get metadata and links to available orthoimages

## Usage

``` r
ortho_request(x)

orto_request(x)
```

## Arguments

- x:

  an `sf`, `sfc` or `SpatVector` object with one or more features
  (requests are based on the bounding boxes of the provided features)

## Value

a data frame with metadata and links to the orthoimages

## Details

The server can return a maximum of 1000 records in a single query. If
your area of interest exceeds this limit, you can generate a grid of
smaller polygons
([`sf::st_make_grid()`](https://r-spatial.github.io/sf/reference/st_make_grid.html))
or a regular grid of points
([`sf::st_sample()`](https://r-spatial.github.io/sf/reference/st_sample.html)).

## See also

[`tile_download()`](https://kadyb.github.io/rgugik/reference/tile_download.md)

## Examples

``` r
if (FALSE) { # \dontrun{
library(sf)
polygon_path = system.file("datasets/search_area.gpkg", package = "rgugik")
polygon = read_sf(polygon_path)
req_df = ortho_request(polygon)

# simple filtering by attributes
req_df = req_df[req_df$composition == "CIR", ]
req_df = req_df[req_df$resolution <= 0.25 & req_df$year >= 2016, ]
} # }
```
