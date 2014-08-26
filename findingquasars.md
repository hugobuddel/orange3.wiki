# Finding Quasars

To develop and test our prototype we search for quasars in the KiDS data in Astro-WISE.

## Training and Testing Data
Placeholder

## Classification Data
The data to be classified can be accessed as follows. It is assumed that a trained classifier exist.
* The scientist specifies that he/she wants to use the latest KiDS dataset. Astro-WISE creates a SourceCollection representing this, but does not create any new data. There is no mechanism for this yet in Astro-WISE.
* The scientist optionally specifies a subset of this data. E.g. only new data, or bright objects, etc. This can be done with the data pulling functionality of SourceCollections.
* The scientist tells Orange that this is the dataset that needs to be classified. E.g. through the highlight catalog SAMP message.
* Orange will subsequently request subsets of the sources (rows) and attributes (columns) of this dataset needed to classify the data. This should almost work with the data pulling functionality added to Orange.

### Preliminary Data

Ultimately, our goal is that prepared datasets are not necessary. Nevertheless, two quasar-related datasets have been prepared. They are available in Astro-WISE as SourceCollections and on Dropbox (in eVisualization/data/quasars) as FITS files.
* SourceCollection 648771 contains 4-band photometric data non-quasars. This is a 4-band catalog made from one KiDS tile where all the quasars have been removed. It is SC-648771-kids-tile-noqso-maglim.fits on Dropbox.
* SourceCollection 648751 contains 4-band photometric data of known quasars. This is a selection of BOSS quasars in the full (at the time of creation) KiDS survey. It is SC-648751-kids-boss-maglim.fits on Dropbox.

Problems with these datasets:
* The relevant attributes for good classification are not part of the dataset; and these cannot yet be pulled automatically. For example, colors are not present.
* They are static, so new data is not included. This includes both new regions of the sky being observed as well as better calibration of existing data.
* The data has to be addressed through 'archival' identifiers such as the SCID or the filename.




