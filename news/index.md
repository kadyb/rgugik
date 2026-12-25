# Changelog

## rgugik 0.4.2

CRAN release: 2025-03-04

- Fixed “*Error in if (nrow(output) == 1000) { : argument is of length
  zero*” in
  [`ortho_request()`](https://kadyb.github.io/rgugik/reference/ortho_request.md)
  and
  [`DEM_request()`](https://kadyb.github.io/rgugik/reference/DEM_request.md).

- Updated data sources in
  [`borders_download()`](https://kadyb.github.io/rgugik/reference/borders_download.md)
  function.

- Added
  [`egib_download()`](https://kadyb.github.io/rgugik/reference/egib_download.md)
  function for downloading Land and Building Register layers (EGiB).
  Thanks to Grzegorz Sapijaszko.

- The list of communes has been updated (as of 06 January 2025).

- Updated BDOO
  ([`geodb_download()`](https://kadyb.github.io/rgugik/reference/geodb_download.md))
  and BDOT10K
  ([`topodb_download()`](https://kadyb.github.io/rgugik/reference/topodb_download.md))
  database sources.

## rgugik 0.4.1

CRAN release: 2024-05-11

- The list of communes has been updated (as of 02 January 2024).

- Update product names in
  [`DEM_request()`](https://kadyb.github.io/rgugik/reference/DEM_request.md).

## rgugik 0.4.0

CRAN release: 2023-02-27

- The
  [`ortho_request()`](https://kadyb.github.io/rgugik/reference/ortho_request.md)
  and
  [`DEM_request()`](https://kadyb.github.io/rgugik/reference/DEM_request.md)
  functions have been updated to the new API version. Now you can
  download the latest orthophotomaps and DEM products.

- Due to the lack of information about SHA in the database, the
  `checkSHA` argument in the
  [`tile_download()`](https://kadyb.github.io/rgugik/reference/tile_download.md)
  function has been deprecated.
