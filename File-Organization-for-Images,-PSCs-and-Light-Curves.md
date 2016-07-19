# Terminology

* **field:** Name of the target field which the unit was commanded to point to (to be defined)  
* **unitid:** Name of unit, e.g. PAN007  
* **cameraid:** First six digits of camera serial number, e.g. ee1d07  
* **start_time:** ISO formatted time (UT) at which the first image of the sequence was taken  
* **picid:** PANOPTES Input Catalog star

Lowercase items are variable.

# Whole Field Images

Stored on unit, by field:

field/cameraid/start_time.cr2 (raw image files)  
field/cameraid/start_time.jpg (jpg files)

# Postage Stamp Cubes (PSCs)

A "pre-processing" algorithm runs on the unit and makes 10,000s of PSCs from whole field images for each PIC star. These are stored on the unit and copied to the cloud:

PSC/unitid/cameraid/start_time/picid.fits

# Light Curves

The PIAA algorithm operates on each batch of PSCs and outputs light curve JSON files. These are stored in a separate file structure on the unit and copied to the cloud, organized by PICID:

LC/picid/unitid/cameraid/start_time.json

# Master Light Curves

An algorithm will operate on all of the light curves for each PIC object on the cloud, and output a master light curve for every object to a Cloud Storage bucket. These will be named with the PICID, and for now are stored as JSON objects like the light curve segments:

MLC/picid.json 