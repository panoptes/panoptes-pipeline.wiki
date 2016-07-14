# List of metadata to add to each image:

* SEQID: a unique identifier for each image sequence.  Proposed format is `[unitid][cameraid]_[start_time_of_sequence]` (e.g. `PAN001A_20160705_010203UT`, unit is PAN001, camera is A, first image of sequence was taken on July 5, 2016 at 01:02:03 UT)
* IMAGEID: a unique identifier of each image.  Proposed format is `[unitid][cameraid]_[start_time_of_image]` (e.g. `PAN001A_20160705_010203UT`, unit is PAN001, camera is A, image was taken on July 5, 2016 at 01:02:03 UT)
* FIELD: the name of the target field which the unit was commanded to point to
* RA: right ascension of the pointing center in HH:MM:SS.S format (in FK5 system)
* DEC: declination of the pointing center in HH:MM:SS.S format (in FK5 system)
* EQUINOX: equinox of the RA and DEC coordinates (should be J2000)
* OBSTIME: ISO formatted time (UT) at which image was taken (image start)
* EXPTIME: exposure time of the image

... more to come


# List of metadata to add to each postage stamp cube (PSC):

* SEQID: a unique identifier for each image sequence.  Proposed format is `[unitid][cameraid]_[start_time_of_sequence]` (e.g. `PAN001A_20160705_010203UT`, unit is PAN001, camera is A, first image of sequence was taken on July 5, 2016 at 01:02:03 UT)
* FIELD: the name of the target field which the unit was commanded to point to
* RA: right ascension of the star in this PSC in HH:MM:SS.S format (in FK5 system)
* DEC: declination of the star in this PSC in HH:MM:SS.S format (in FK5 system)
* EQUINOX: equinox of the RA and DEC coordinates (should be J2000)
    * NOTE: this coordinate (RA, DEC, EQUINOX) is the catalog position of the star of interest, not the measured position in the astrometric solve of this image.  This is done to make this coordinate identical across different image sequences, images, and units.
* OBSTIME: ISO formatted time (UT) at which the first image of the sequence was taken
* TIMENNNN: ISO formatted time (UT) at which the NNNNth image was taken.
    * NOTE: There will be NNNN instances of this keyword (similarly EXPTNNNN below) from 0001 to NNNN where NNNN is the number of images in the sequence.  These are all recorded because we can not assume perfect spacing of each image acquisition and it allows for the loss or filtering out of images which creates gaps within the sequence.  Each instance of this keyword should match the OBSTIME keyword of the image which it corresponds to.
* EXPTNNNN: Exposure time in seconds for the NNNNth image in the cube.
* XPIXORG: The X pixel position of the (0,0) pixel in the postage stamp within the original image.
* YPIXORG: The Y pixel position of the (0,0) pixel in the postage stamp within the original image.
    * NOTE:  The (0,0) pixel in each image should always be the same color in the Bayer array (i.e. red).