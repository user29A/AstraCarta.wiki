AstraCarta searches a catalogue using AstroQuery for bright sources in an image field with search parameters provided by the user.

A call to astracarta returns a Boolean which indicates whether or not any sources were found which match the criteria. If false, no output is produced at all; if true, then outputs are provided in a created subdirectory of the working location, or a user-specified location.

The output is optionally an image field plot of the sources, and either a .csv file table or a FITS binary table (.fits) of the relevant catalogue entries. By default all catalogue entries from the queue source are saved in the file, otherwise a user may optionally specify the specific catalogue entries which they desire to be saved in the output table.

AstraCarta also facilitates automatic updating of catalogue right ascension and declination to a specific epoch date where proper motions are present. This is helpful for precise astrometry concerns.

## Mandatory Arguments
**(Boolean) astracarta -ra double -dec double -fieldscale double -fieldwidthpix double -fieldheightpix double -maglimit double**

### -ra

Field center in degree.degree format.

### -dec

Field center in degree.degree format.

### -scale

The platescale of the detector, units in arcseconds per pixel. Identical with the CDELT keyword from a WCS solution.

### -pixwidth

The width of the image field, units in image pixels.

### -pixheight

The height of the image field, units in image pixels.

### -maglimit

The magnitude in the default or specified filter below which to flag as valid sources for the output. Pass an unreasonably low magnitude (ex. 30) to save all sources.

## Options

### -buffer

A buffer surrounding the nominal field to expand the search query into. Units in arcminutes. If a buffer is provided, the buffer is applied in RA & DEC axes for a square query (making a larger square), or as an increase in the query radius for a circle query.

### -shape

"circle" or "square" (default). Specify either a circular field or a square field. Circular field issues a CIRCLE query, whereas square issues a POLYGON query with field corners determined via the scale, pixwidth, pixheight, and field center coordinates ra & dec in an ad-hoc WCS solution.

### -rotation

If this option is provided, then the polygon query for a square field is rotated on the sky by this amount. Units in degrees. Redundant with a circle field query and thus throws an exception in this case.

### -catalogue

Specify which catalogue to search. Current options are:

"GaiaDR3" (default)

### -filter

Specify which filter of the catalogue to sort by and select the brightest sources from (default 500 points or set by -ncatquery). This also specifies which filter to use for the maglimit. Current options are:

GaiaDR3: "bp" (blue), "g" (green)(default), "rp" (red)

### -imageout

Output an image field displaying maglimit sources.

### -outdir

Directory within which to output the results within a subfolder. Default is the current working directory, where the results will be placed within a subfolder. If the directory does not exist, it will be attempted to be created.

### -outformat

Option to specify the output table format, either: "csv" (default) or "fits" (binary table).

### -forcenew

If a filename for this field already exists, then the call to AstroQuery is skipped and the existing file is used to collate relevant sources. Therefore, use this option to force a new query of the field. Useful if the field scale, sizes, buffer, etc., have changed but the field center is the same, and a filename for this field position already exists.

### -nquery

The number of brightest entries of the specified or default filter to request from the catalogue or service for the specified region. Default is 500. Pass 0 (zero) to retrieve all sources in the search region: WARNING - this can make the query take several minutes and longer to complete. 

### -pmepoch

Unit is double as year.year. If this option is provided, then catalogue entries which have a valid proper motion value (not NaN) will have their ra & dec values updated to the provided epoch date, and ONLY these valid entries will be saved to the output table. If this option is not provided, then the ra & dec values remain as their given catalogue entries at its epoch.

### -pmlimit

This option is only valid in combination with -pmepoch. This option limits the output return to sources whose absolute value of proper motion is less than or equal to the provided value. Units in milliarcseconds per year, double value.

### -entries

A string of the queue source catalogue entries which should be saved to the output table, separated by spaces. One must be aware of the table column header names from the specific catalogue or service which they are queueing. For example, for the GaiaDR3 archive, the default query is for the entries:

"ref_epoch, ra, ra_err, dec, dec_err, pmra, pmra_err, pmdec, pmdec_err, phot_bp_mean_mag, phot_g_mean_mag, phot_br_mean_mag"

Thus, if entries is supplied, it _appends_ additional entries to the above default. For example if you additionally wanted the absolute value of proper motion then passing entries="pm" would append " pm" to the above string.

If a user desires all column entries, then pass entries="all".
