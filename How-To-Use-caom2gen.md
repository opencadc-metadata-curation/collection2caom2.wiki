# Introduction

The application caom2gen uses blueprints to capture the mapping of the TDM to the CAOM2 data model.

# caom2gen

This application creates [CAOM2 observations](http://www.opencadc.org/caom2/) from FITS files. It does this by creating or augmenting a CAOM2 Observation record, which can then be dumpted to stdout or to disk, in xml format.

The caom2gen application creates the Observation record using information contained in a FITS file. The python module fits2caom2, from the python package caom2utils, examines the FITS file and uses a blueprint, embodied in an instance of the ObsBlueprint calss, to define default values, override values, and mappings that connect FITS header keywords to corresponding CAOM2 values and attributes.

There are two alternate ways to provide input file metadata to the caom2gen application:
* have the file located on disk, and use the --local parameter
* have the file located in an archive CADC. The artifact URI portion of the lineage parameter will be used to resolve the archive and file name.

## How to install this program

```
pip install caom2utils
```

## How to use this program

See the [ObservationGeneration](https://github.com/opencadc/caom2tools/tree/master/caom2utils) section.

# Observation Blueprints

The blueprint is one way to capture the mapping of the telescope data model (TDM) to the CAOM2 data model. It is a set of key-value pairs, where the values have three possible representations.

The three representations are: defaults, overrides, and FITS keyword mappings.

There is a sample blueprint in [this file](https://github.com/opencadc-metadata-curation/collection2caom2/blob/master/test_obs.blueprint).

The keys are the long-form names for the CAOM2 model elements and attributes. The complete set of valid keys can be found by executing the following, and looking for the class ObsBlueprint documentation in the output:

    python
    > import caom2utils
    > help(caom2utils.fits2caom2)

The blueprint may be constructed as a file provided to caom2gen via a command-line parameter, or programatically. 

## Changing What a Blueprint Looks Like, By Extension

A blueprint may be provided by one of two ways: as a file on disk, or programmatically.

### File Blueprint Usage

    Observation.observationID = ['OBSID'], default = test_obs
    Plane.dataRelease = 2017-08-31T00:00:00
    Chunk.position.coordsys = ['RADECSYS,RADESYS']

   * Observation.observationID provides a default value of 'test_obs', which is used if the keyword 'OBSID' does not exist in the FITS file.
   * Plane.dataRelease provides an override value, which is always used.
   * Chunk.position.coordsys provides a list of FITS keywords to try. If the first value is not in the FITS header, the second one is queried. If neither of them exist, there were be no value for Chunk.position.coordsys in the CAOM2 observation.

### Programmatic Blueprint Usage 

An example of this implementation is in (https://github.com/opencadc-metadata-curation/vlass2caom2)

    bp = ObsBlueprint(position_axes=(1,2), time_axis=3, energy_axis=4, polarization_axis=5, observable_axis=6)
    bp.set_default('Observation.observationID', 'test_obs')
    bp.set('Plane.dataRelease', '2017-08-31T00:00:00')
    bp.add_fits_attribute('Chunk.position.coordsys', 'RADECSYS')
    bp.add_fits_attribute('Chunk.position.coordsys', 'RADESYS')

   * Observation.observationID provides a default value of 'test_obs', which is used if the keyword 'OBSID' does not exist in the FITS file.
   * Plane.dataRelease provides an override value, which is always used when setting the plane-level data release data in the CAOM2 instance.
   * Chunk.position.coordsys provides a list of FITS keywords to try.

To make WCS content available in the blueprint, as opposed to setting the indices in the ObsBlueprint constructor, as many of the following functions for which there is metadata in a FITS file, may be called on a blueprint instance:

    bp = ObsBlueprint()
    bp.configure_position_axes() 
    bp.configure_energy_axis() 
    bp.configure_time_axis()
    bp.configure_polarization_axis() 
    bp.configure_observable_axis()


