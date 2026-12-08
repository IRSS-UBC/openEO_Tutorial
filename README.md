# openEO: Satellite Data Processing and Batch Downloading

This repository provides a practical Python tutorial for processing and downloading satellite imagery using the [openEO](https://openeo.org/) framework and the Copernicus Data Space Ecosystem (CDSE).

The tutorial demonstrates how to generate cloud-masked Sentinel-2 true-colour composites across southern British Columbia. The workflow is designed to be readily adaptable to other satellite collections, geographic regions, temporal periods, spatial resolutions, and processing requirements.

## Key features

- Connecting to openEO and exploring available satellite data collections.
- Performing server-side quality masking, temporal compositing, and spatial resampling.
- Dividing large study areas into manageable processing tiles.
- Submitting, monitoring, and downloading batch processing jobs.
- Resuming interrupted workflows without reprocessing completed tiles.
- Combining downloaded tiles into a single raster mosaic.

## Getting started

1. Download or clone this repository.
2. Open the Jupyter notebook in your preferred Python environment.
3. Install the required dependencies and authenticate with your CDSE account.
4. Configure the processing parameters and output directory.
5. Execute the notebook sequentially.

The notebook includes detailed annotations and configurable parameters to facilitate adaptation to other remote sensing applications.

## Disclaimer

This is an independently developed example workflow intended to provide an accessible, adaptable starting point for remote sensing applications. I am not affiliated with the development of openEO or its underlying software packages.
