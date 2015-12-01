# Demo SourceCollection Datasets

## Universe1
* Few attributes (15).
* Intermediate sources (100k).
* Data not stored.
```
context.set_project("KIDS")
universe1 = (SourceCollection.SCID == 1719221)[0]
 print universe1
Name of SourceCollection : SA of 1547341: KIDS_351.7_-33.1_double_image_mode_GAAP
SourceCollection ID      : 1719221, persists: True
Checked                  : True
Parameters in list : ['SLID', 'SID', 'DEC_i', 'CLASS_STAR_i', 'RA_i', 'MAG_AUTO_i', 'MAG_ISO_i', 'MAG_APER_i', 'DEC_r', 'CLASS_STAR_r', 'RA_r', 'POSANG_r', 'MAG_AUTO_r', 'MAG_ISO_r', 'MAG_APER_r']
.sourcelist_sources : SLID    15802281, nos 110656, noa 54
.data               : tableid None, nos 110656, noa 15
```

## Universe2
* Few attributes (15).
* Intermediate sources (100k).
* Data stored.
* 2a with lineage, 2b without lineage.
```
universe2a = Pass()
universe2a.parent_collection = universe1
universe2a.name = "demouniverse2a"
universe2a.data = universe1.data
universe2a.create_empty_sourcelist_data()
universe2a.store_data(optimize=False)
universe2a.commit()
universe2a.SCID
1850941

universe2b = External()
universe2b.sourcelist_data = universe2a.sourcelist_data
universe2b.sourcelist_sources = universe2a.sourcelist_data
universe2b.name = "demouniverse2b"
universe2b.origin = "External of 1850941"
universe2b.attribute_names = universe2a.attribute_names
universe2b.attribute_columns = universe2a.attribute_columns
universe2b.commit()
universe2b.load_data()
universe2b.SCID
1850951
```

## Universe3
* Few attributes (15).
* Few sources (5k).
* Data stored.
* 3a with lineage, 3b without lineage.
```
universe3a = FilterSources()
universe3a.parent_collection = universe1
universe3a.set_query(' "MAG_APER_i" < 22.0 ')
universe3a.load_data()
universe3a.create_empty_sourcelist_data()
universe3a.name = "demouniverse3a"
universe3a.store_data(optimize=False)
universe3a.commit()
universe3a.SCID
1850831

universe3b = External()
universe3b.sourcelist_data = universe3a.sourcelist_data
universe3b.sourcelist_sources = universe3a.sourcelist_data
universe3b.name = "demouniverse3b"
universe3b.origin = "External of 1850831"
universe3b.attribute_names = universe3a.attribute_names
universe3b.attribute_columns = universe3a.attribute_columns
universe3b.load_data()
universe3b.commit()
universe3b.SCID
1850841
```

## Universe 4
* Works well with classifier.

```
query = ' ( ("CLASS_STAR" <= 0.1) OR ("CLASS_STAR" >= 0.9) ) AND ("FLUX_RADIUS" BETWEEN 0 AND 10) AND ("MAG_ISO" BETWEEN 14 AND 25) '
fs = FilterSources()
fs.parent_collection = universe # demotile 899281
fs.set_query(query)
fs.data.number_of_sources()
25127
fs.name = "demouniverseclassifystars"
#fs.commit()
fs.SCID
1881261
fs.create_empty_sourcelist_data()
fs.store_data(optimize=False)
fs.commit()

universe4b = External()
universe4b.sourcelist_data = fs.sourcelist_data
universe4b.sourcelist_sources = fs.sourcelist_data
universe4b.name = "demouniverseclassifystarsb"
universe4b.origin = "External of 1881261"
universe4b.attribute_names = fs.attribute_names
universe4b.attribute_columns = fs.attribute_columns
universe4b.load_data()
universe4b.commit()
context.publish(universe4b, 3, commit = True)
universe4b.SCID
1881271

samp = Samp()
universe4b = (SourceCollection.name == "demouniverseclassifystarsb").max('creation_date')
```