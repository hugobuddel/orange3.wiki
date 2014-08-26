# Finding Quasars

To develop and test our prototype we search for quasars in the KiDS data in Astro-WISE.

Ultimately, we will have a living classification of celestial objects. This classification will never be perfect, and there can be disagreement amongst scientist about edge cases.

It needs to be discussed how such a living classification is maintained in Astro-WISE.

## Training and Testing Data, achievable scenario for prototype
Creating a classifier is done as follows, possibility 1.
* The scientist requests the catalog with all known quasars. Initially we can use the BOSS DR7 Quasar list for this purpose.
* The scientist requests the latest KiDS data for the known quasars. Astro-WISE creates a SourceCollection representing this, but does not create any new data. There is no mechanism for this yet in Astro-WISE.
* The scientist requests a catalog of KiDS that certainly has no quasars. (This should certainly not include the known quasars, but perhaps also not the objects that might be a quasar.)
* The scientist combines the two catalogs with labels indicating whether the objects are quasars or not.
* The scientist tells Orange that this is the dataset that will be used to create the classifier. E.g. through the highlight catalog SAMP message.
* Orange will subsequently request subsets of the sources (rows) and attributes (columns) of this dataset needed to train and test the classifier. This should almost work with the data pulling functionality added to Orange.

Creating a training set possibility 2. Similar to 1, except scientist requests directly classified catalog of objects in latest KiDS data. In the background, Astro-WISE performs the steps of possibility 1 autonomously. This requires a good way of storing classifications in Astro-WISE, which is experimental.
* The scientist specifies that he/she wants to use the latest KiDS dataset. Astro-WISE creates a SourceCollection representing this, but does not create any new data. There is no mechanism for this yet in Astro-WISE. For now we can use a prepared SourceCollection (which also does not exist yet).
* The scientist requests a subset of KiDS that contains objects for which it's fairly certain that they are either a quasar or not.
  * Astro-WISE will for each source determine whether there is a reliable quasar classification available. At the moment these are not available. This might be implemented using AttributeCalculators or through identification with known quasar catalogs such as the BOSS QSO list.
* The scientist tells Orange that this is the dataset that will be used to create the classifier. E.g. through the highlight catalog SAMP message.
* Orange will subsequently request subsets of the sources (rows) and attributes (columns) of this dataset needed to train and test the classifier. This should almost work with the data pulling functionality added to Orange.


Creating a training set possibility 3. Similar to 1 or 2, but with non-binary classification. E.g. a probability measure of the objects being a quasar or not.

## Classification Data, assuming perfect scenario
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




