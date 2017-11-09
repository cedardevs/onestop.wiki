This is a template checklist, which can be copied into an issue (or multiple issues) to help track release preparation activities.

## Manual UI checks

### Set up the test environment

```
- [ ] Deploy the latest candidate to the SciApps demo site
- [ ] Reset the indices and reload the data.
```

### General checks

```
- [ ] Verify CSS changes work across browsers
  - [ ] IE 11 on AdminLan
  - [ ] Firefox latest
    - [ ] on Mac
    - [ ] on AdminLan
  - [ ] Chrome Latest
    - [ ] on Mac
    - [ ] on AdminLan
  - [ ] Safari
  - [ ] Opera
  - [ ] Confirm supported browser docs: [Supported Browsers](https://github.com/cedardevs/onestop/wiki/OneStop-Client-Supported-Browsers)
- [ ] Use chrome devtools mobile view to check how it looks on devices.
  - rotate to landscape views
- [ ] Landing page functionality
  - [ ] Summary lists expected number of collections (410) and granules (51)
  - [ ] Correct Version #
  - [ ] Links in the header menu and footer work
- [ ] General page responsiveness (adjust window size between large and small)
  - [ ] Does landing page adjust gracefully?
  - [ ] Do header links collapse to hamburger menu on small window? 
  - [ ] Do header and footer elements stay contained within their respective parent? 
  - [ ] If all keyword categories are expanded on search page, do they stay visible (push footer down)? 
  - [ ] Do result cards respond to page adjustments? 
  - [ ] Does an open collection detail view realign elements cleanly on each tab?
```

### Search Verification

#### Keywords
```
  - [ ] From landing page, click 'Weather' in Search By Topic. Results count is 52. Confirm clicking `Show More Results` button loads 20 additional results, after 2 clicks button disappears and section header states 'Search Results (showing 52 of 52)'
  - [ ] All cards show thumbnail images or black overlay in event image is slow to load/not available (external service; either of these are okay)
  - [ ] Keywords Data Theme shows:
    - Agriculture (1)
    - Atmosphere (15)
    - Biological Classification (1)
    - Biosphere (1)
    - Climate Indicators (1)
    - Cryosphere (1)
    - Oceans (51)
  - [ ] Confirm keyword labels are rendered and functioning accurately:
    - Drill down through Data Theme, verifying labels match 'Atmosphere' > 'Atmospheric Winds' > 'Surface Winds' > 'U/V Wind Components'.
    - Select keyword above. Tag above collection cards reads 'U/V Wind Components'.
    - Open collection card. Verify tag appears as 'U/V Wind Components' in 'Themes' section.
    - Back to Keywords, confirm 'Anemometers' and 'MOCNESS Plankton Net' under 'Instruments' category.
    - Select both in facet menu. Confirm string format is consistent in tags.
    - Open collection card and confirm format again under 'Instruments' category.
    - Look for last `search` request in browser dev tools. Confirm request payload is: 
{"queries":[{"type":"queryText","value":"weather"}],"filters":[{"type":"facet","name":"science","values":["Atmosphere > Atmospheric Winds > Surface Winds > U/V Wind Components"]},{"type":"facet","name":"instruments","values":["ANEMOMETERS","MOCNESS > MOCNESS Plankton Net"]}],"facets":true,"page":{"max":20,"offset":0}}
```

#### Temporal
```
```

#### Spatial
```
```


  - [ ] Keywords Data Theme shows:
  - [ ] Keywords Data Theme shows:
  - [ ] Keywords Data Theme shows:
  - [ ] Keywords Data Theme shows:



  - [ ] Collection Detail View -- confirm the following against the data result attributes (found in the search request) for the single card rendered (title: '[...] (BCO-DMO)):
    - Information on the card should ma



DEM
```
  - [ ] search for 'dem' lists 305 result
  - [ ] cards show thumbnail images or generate thumbnail maps
  - [ ] show more correctly loads additional results
  - [ ] facet hierarchy Data Theme shows:
    - Land Surface (255)
    - Oceans (277)
    - Paleoclimate (6)
    - Terrestrial Hydrosphere (6)
  - [ ] facet hierarchy Data Resolution shows:
    - 1 meter - < 10 meters (8)
    - 1 meter - < 15 meters (1)
    - 1 meter - < 30 meters (255)
    - 1 meter - < 90 meters (2)
    - 100 meters - < 250 meters (1)
    - 30 meters - < 100 meters (1)
    - < 1 meter (271)
    - H: 1 meter - < 30 meters (6)
    - V: < 1 meter (8)
  - [ ] filtering with start date 2009-11-11 00:00:00 has in 75 results
  - [ ] viewing a collection correctly shows
    - the title of the collection
    - the bounding box on a map
    - the dates and coordinates
  - [ ] the description tab shows the thumbnail image (if available), or the map (if available)
  - [ ] the matching files tab correctly shows the access protocols and a list of data access links
  - [ ] DEMs are expected to only have a single item listed under matching files
  - [ ] data access links go to the expected locations
```
CO-OPS
```
  - [ ] search for 'coops' lists 306 results
  - [ ] card shows thumbnail images
  - [ ] facet hierarchy Data Theme shows:
    - Atmosphere (1)
    - Oceans (1)
  - [ ] facet hierarchy does not have Data Resolution
  - [ ] matching files tab shows FTP and Web protocols
  - [ ] matching files tab shows the first 20 files
  - [ ] hovering over a file correctly centers the map and highlights the specific file result
  - [ ] the load more shows additional granules
  - [ ] data access links go to the expected locations
```

### Edge cases, bug fixes, etc

```
- [ ] results with no thumbnail image show a map
- [ ] map display for results that cross dateline and meridian boundaries
  - [ ] the bounding box for the collection shows correctly
  - [ ] granules show correctly, and have the correct behavior on hover
    - verify both point and bounding box geometries in granules
- [ ] poor data quality (missing description, no geometry, etc) does not break the UI
```

### Error conditions

TBD

### Accessibility and 508 compliance

TBD

## Code verification

```
- [ ] update libraries to the latest, if possible
- [ ] OWASP
- [ ] Run retire -p on client code [Retire JS](https://retirejs.github.io/retire.js/)
- [ ] Run /gradlew dependencyCheckAnalyze --info 
```