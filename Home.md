AstraCarta searches a catalogue using AstroQuery for bright sources in an image field with search parameters provided by the user.

A call to astracarta returns a string of the filename of the written table of found sources. Returns an empty string if no sources were found or no table was written.

The output is either a .csv file table or a FITS binary table (.fits) of the relevant catalogue entries, and optionally an image field plot of the sources.

AstraCarta also facilitates automatic updating of catalogue right ascension and declination to a specific epoch date where proper motions are present. This is helpful for precise astrometry concerns.

## Mandatory Arguments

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

## Options

### -maglimit

The magnitude in the default or specified filter below which to flag as valid sources for the output. Pass an unreasonably low magnitude (ex. 30) to save all sources.

### -buffer

A tolerance buffer surrounding the nominal field to expand the search query into. Units in arcminutes. This field can be negative, if one wishes to mitigate image padding in the query.

### -offsetra

Offset the center of the query region in right ascension. Units in arcminutes.

### -offsetdec

Offset the center of the query region in declination. Units in arcminutes.

### -shape

Shape of field to query: "rectangle" (default) or "circle". Circle may only be used if pixwidth and pixheight are equal. Rectangle query uses a polygon query with corners defined by an ad-hoc WCS given the supplied field parameters, whereas circle uses a radius.

### -rotation

If this option is provided, then the polygon query for a rectangle field is rotated on the sky by this amount. Units in degrees. Redundant with a circle field query and thus throws an exception in this case.

### -catalogue

Specify which catalogue to search. Current options are:

"GaiaDR3" (default)

### -filter

Specify which filter of the catalogue to sort by and select the brightest sources from (default 500 points or set by -ncatquery). This also specifies which filter to use for the maglimit. Current options are:

GaiaDR3: "bp" (blue), "g" (green)(default), "rp" (red)

### -forcenew

Force new astroquery. The raw query is saved with a filename based on a hash of the astroquery parameters, and therefore should be unique for unique queries, and the same for the same queries. The exception is for the "entries" option which cannot be hashed non-randomly. Therefore if everything else stays the same except for "entries", one would need to force a new query.

### -imageout

Output an image field plot with maglimit sources marked.

### -imageshow

Show the image field plot.

### -outdir

Directory to save files. By default files are saved in the current working directory.

### -outname

The name to use for output files. If not supplied a settings-consistent but random hash will be used for output file names. Existing filenames will not be overwritten.

### -fitsout

Output results table format as FITS binary table (instead of csv).

### -rmvrawquery

Remove the raw query folder and its contents after running. This will force future astroqueries.

### -nquery

Number of brightest sources in the filter to retreive from the query service. Pass 0 to retreive all sources. Default 500.

### -pmepoch

Pass the year.year value of the observation to update the RA and Dec entries of the table with their proper motion adjustments, given the catalogue reference epoch. Only entries in the query which have valid proper motion entries will be saved to output.

### -pmlimit

Limit the output to proper motions whose absolute value are less than pmlimit. Milliarcseconds per year.

### -entries

A commaspace ", " separated list of source columns to request from the query. Pass entries="all" to get everything from the query source. Default is for GaiaDR3, 

entries="ref_epoch, ra, ra_err, dec, dec_err, pmra, pmra_err, pmdec, pmdec_err, pm, phot_bp_mean_mag, phot_g_mean_mag, phot_rp_mean_mag". 

Thus, if entries is supplied, it appends additional entries to the default. For example if you additionally wanted the absolute value of proper motion errors then passing entries="pm_error" would append ", pm_error" to the string.

### -notableout

Do not write an output file even when sources have been found. Useful if only wanting to view images but don''t want to fill up a directory with table results.

### -silent

Do not output process milestones to command window. Default false.

### -overwrite 

Overwrite the output table/image if one is produced, instead of appending an instance number.
