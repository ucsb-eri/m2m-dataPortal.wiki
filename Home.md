# m2m-dataPortal

**dataportal.py** is a Python2 script used for the creation of sqlite3 databases from data files in the m2m directory. The base (project root) of the project is located at: 

```/home/biogeog/projects/macrosystem/m2m-dataPortal/```


## Object-oriented approach:
* class for imports
* class for data files
* class for database logic 
    * creating tables
    * writing imports/data files to db
    * reading file paths from db? <-- not sure yet 

## Model-View controller implementation
* model: dataportal.db
* view: website UI/front end
    * takes file paths from controller (dataportal.py) and serves the data files for downloading
* controller: dataportal.py
    * executes db queries
    * translates db data to file paths

### Answered Questions:
* What file types for the data should program be able to support?
    * Irrelevant, just need to serve files to users.
* difference between imports and datafiles
    * imports: mainly the tier 1 directories for now (`/rootdir/tier1/tier2`)
        * For example: `./webroot/data/downscaled_climate_grids/california/`
    * data files: mainly the subdirectories under the imports
        * For example: `./webroot/data/downscaled_climate_grids/california/CA270m/`
        * and so on, other subdirectories under those dirs we can add to data files, but changing relative path to the project root
* what classes do we want?
    * imports class, data class, anything that works for now
    * might have to revisit this later

### Unanswered Questions / TODO:
* website front end after done with dataportal.py