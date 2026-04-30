# c) GENERAL MetOffice case - creating remapping weights for atmosphereAGRIF simulations on Azure Spice

Here we document the steps to generate the INPUT files for an AGRIF zoom. In this exsmple, the zoom cover the Gulf Stream (GS) area and has an horizontal resolution of 1/12 of degree (but the same methodology applies to any resolution).

## 1. Weights for interpolating atmoshperic forcing

1.1 Generated with the [u-db735/trunk@279654](https://code.metoffice.gov.uk/trac/roses-u/browser/d/b/7/3/5/trunk?rev=279654) (bilinear) and [u-db735/trunk@279669](https://code.metoffice.gov.uk/trac/roses-u/browser/d/b/7/3/5/trunk?rev=279669) (bicubic) suites. Since all the atmospheric variables are defined on the T-grid, we just need to compute the `Weights/t_2_t` interpolation weights (both bilinear and bicubic weights).