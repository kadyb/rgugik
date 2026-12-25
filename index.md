# rgugik

**rgugik** is an R package for downloading open data from resources of
[Polish Head Office of Geodesy and
Cartography](https://www.gov.pl/web/gugik) including:

- [Orthophotomaps](https://www.geoportal.gov.pl/pl/dane/ortofotomapa-orto/)
- [General Geographic
  Database](https://www.geoportal.gov.pl/pl/dane/baza-danych-obiektow-ogolnogeograficznych-bdoo/)
- [Topographic
  Database](https://www.geoportal.gov.pl/pl/dane/baza-danych-obiektow-topograficznych-bdot10k/)
- [Register of Towns, Streets and Addresses](https://emuia.gugik.gov.pl)
- [State Register of Geographical
  Names](https://www.geoportal.gov.pl/pl/dane/panstwowy-rejestr-nazw-geograficznych-prng/)
- [State Register of
  Borders](https://www.geoportal.gov.pl/pl/dane/panstwowy-rejestr-granic-prg/)
- [Land and Building
  Registers](https://www.geoportal.gov.pl/pl/dane/ewidencja-gruntow-i-budynkow-egib/)
- Location (geometry) of cadastral parcels using TERYT (parcel ID) or
  coordinates
- [3D models of
  buildings](https://www.geoportal.gov.pl/pl/dane/inne-dane/modele-3d-budynkow/)
- [Real Estate Price
  Registry](https://www.geoportal.gov.pl/pl/dane/rejestr-cen-nieruchomosci-rcn/)
- Various digital elevation models as:
  - [Digital terrain
    model](https://www.geoportal.gov.pl/pl/dane/numeryczny-model-terenu-nmt/)
  - [Digital surface
    model](https://www.geoportal.gov.pl/pl/dane/numeryczny-model-pokrycia-terenu-nmpt/)
  - [Point
    cloud](https://www.geoportal.gov.pl/pl/dane/dane-pomiarowe-lidar-lidar/)

It is also possible to geocode addresses or objects using the
[`geocodePL_get()`](https://kadyb.github.io/rgugik/reference/geocodePL_get.md)
function.

**Corresponding functions**

| Function | Input | Dastaset EN | Dataset PL |
|:---|:---|:---|:---|
| [`ortho_request()`](https://kadyb.github.io/rgugik/reference/ortho_request.md), [`tile_download()`](https://kadyb.github.io/rgugik/reference/tile_download.md) | geometry | Orthophotomap | Ortofotomapa |
| [`geodb_download()`](https://kadyb.github.io/rgugik/reference/geodb_download.md) | voivodeship | General Geographic Database | Baza Danych Obiektów Ogólnogeograficznych |
| [`topodb_download()`](https://kadyb.github.io/rgugik/reference/topodb_download.md) | county | Topographic Database | Baza Danych Obiektów Topograficznych |
| [`emuia_download()`](https://kadyb.github.io/rgugik/reference/emuia_download.md) | commune | Register of Towns, Streets and Addresses | Ewidencja Miejscowości, Ulic i Adresów |
| [`egib_download()`](https://kadyb.github.io/rgugik/reference/egib_download.md) | county | Land and Building Register | Ewidencja Gruntów i Budynków |
| [`geonames_download()`](https://kadyb.github.io/rgugik/reference/geonames_download.md) | type | State Register of Geographical Names | Państwowy Rejestr Nazw Geograficznych |
| [`borders_get()`](https://kadyb.github.io/rgugik/reference/borders_get.md), [`borders_download()`](https://kadyb.github.io/rgugik/reference/borders_download.md) | type | State Register of Borders | Państwowy Rejestr Granic |
| [`parcel_get()`](https://kadyb.github.io/rgugik/reference/parcel_get.md) | parcel ID, coordinates | Location of cadastral parcels | Lokalizacja działek katastralnych |
| [`models3D_download()`](https://kadyb.github.io/rgugik/reference/models3D_download.md) | county | 3D models of buildings | Modele 3D budynków |
| [`rcn_download()`](https://kadyb.github.io/rgugik/reference/rcn_download.md) | county | Real Estate Price Registry | Rejestr Cen Nieruchomości |
| [`DEM_request()`](https://kadyb.github.io/rgugik/reference/DEM_request.md), [`tile_download()`](https://kadyb.github.io/rgugik/reference/tile_download.md) | geometry | Digital elevation models | Cyfrowe modele wysokościowe |

There are the additional functions for obtaining digital terrain model:

- [`pointDTM_get()`](https://kadyb.github.io/rgugik/reference/pointDTM_get.md)
  for small areas (high resolution grid)
- [`pointDTM100_download()`](https://kadyb.github.io/rgugik/reference/pointDTM100_download.md)
  for voivodeships areas (low resolution grid)
- [`minmaxDTM_get()`](https://kadyb.github.io/rgugik/reference/minmaxDTM_get.md)
  to find the minimum and maximum elevation (small areas)

The names of administrative units and their IDs are included in these
objects:

- `voivodeship_names` (16)
- `county_names` (380)
- `commune_names` (2479)

## Installation

You can install the released version from
[CRAN](https://cran.r-project.org/) with:

``` r

install.packages("rgugik")
```

You can install the development version from
[GitHub](https://github.com) with:

``` r

# install.packages("remotes")
remotes::install_github("kadyb/rgugik")
```

## Usage

### Orthophotomap

- [`ortho_request()`](https://kadyb.github.io/rgugik/reference/ortho_request.md) -
  returns a data frame with metadata and links to the orthoimages for a
  given geometry (point, line or polygon)
- [`tile_download()`](https://kadyb.github.io/rgugik/reference/tile_download.md) -
  downloads orthoimages based on the data frame obtained using the
  [`ortho_request()`](https://kadyb.github.io/rgugik/reference/ortho_request.md)
  function

``` r

library(rgugik)
library(sf)
library(stars)

polygon_path = system.file("datasets/search_area.gpkg", package = "rgugik")
polygon = read_sf(polygon_path)

req_df = ortho_request(polygon)

# select the oldest image
req_df = req_df[req_df$year == 2001, ]

# print metadata
t(req_df)
#>             30                                                                              
#> sheetID     "N-33-130-D-b-2-3"                                                              
#> year        "2001"                                                                          
#> resolution  "1"                                                                             
#> composition "RGB"                                                                           
#> sensor      "Satellite"                                                                     
#> CRS         "PL-1992"                                                                       
#> date        "2001-01-01"                                                                    
#> isFilled    "TRUE"                                                                          
#> URL         "https://opendata.geoportal.gov.pl/ortofotomapa/41/41_3756_N-33-130-D-b-2-3.tif"
#> filename    "41_3756_N-33-130-D-b-2-3"                                                      
#> seriesID    "41"

# download image
tile_download(req_df)
#> 1/1

img = read_stars("41_3756_N-33-130-D-b-2-3.tif")
plot(st_rgb(img), main = NULL)
```

![](reference/figures/README-f1-1.png)

### Administrative boundaries

``` r

library(rgugik)
library(sf)

# get counties from opolskie voivodeship (TERYT 16)
counties = county_names
counties = counties[substr(counties$TERYT, 1, 2) == "16", "TERYT"]
counties_geom = borders_get(TERYT = counties)
plot(st_geometry(counties_geom), main = "Opolskie")
```

![](reference/figures/README-f2-1.png)

### Vignettes

More advanced examples of the practical (step by step) use of this
package can be found in the vignettes:

- [Orthophotomap](https://kadyb.github.io/rgugik/articles/orthophotomap.html)
- [Digital elevation
  model](https://kadyb.github.io/rgugik/articles/DEM.html)
- [Topographic
  Database](https://kadyb.github.io/rgugik/articles/topodb.html)

## Acknowledgment

[Head Office of Geodesy and Cartography in
Poland](https://www.gov.pl/web/gugik) is the main source of the provided
data. The data is made available in accordance with the [Act of May 17,
1989 Geodetic and Cartographic
Law](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU19890300163)
(amended on 16 April 2020).

All datasets can be explored interactively using the
[Geoportal](https://mapy.geoportal.gov.pl).

## Contribution

Contributions to this package are welcome. The preferred method of
contribution is through a GitHub pull request. Feel also free to contact
us by creating [an issue](https://github.com/kadyb/rgugik/issues). More
detailed information can be found in the
[CONTRIBUTING](https://github.com/kadyb/rgugik/blob/master/CONTRIBUTING.md)
document.

Maintainers and contributors must follow this repository’s [CODE OF
CONDUCT](https://github.com/kadyb/rgugik/blob/master/CODE_OF_CONDUCT.md).

## Citation

To cite **rgugik** in publications, please use the following
[article](https://doi.org/10.21105/joss.02948):

``` R
Dyba, K. and Nowosad, J. (2021). rgugik: Search and Retrieve Spatial Data from the Polish Head Office of Geodesy and Cartography in R. Journal of Open Source Software, 6(59), 2948, https://doi.org/10.21105/joss.02948
```

BibTeX version can be obtained with `citation("rgugik")`.

## Related projects

If you don’t feel familiar with R, there is a similar
[QGIS](https://www.qgis.org/) tool in the
[EnviroSolutions](https://github.com/envirosolutionspl) repository.
