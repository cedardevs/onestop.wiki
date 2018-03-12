This is a template checklist, which can be copied into an issue (or multiple issues) to help track release preparation activities.

```
## Manual UI checks

### Set up the test environment

- [ ] Deploy the latest candidate to the SciApps demo site
- [ ] Reset the indices and reload the data.

### General checks
- [ ] Landing page functionality
  - [ ] Correct Version # (visible in the footer of the page)
  - [ ] "About Us" page lists expected number of collections (414) and granules (51). These numbers are reflective of the test data from Ansible (clean CU deployment with empty ElasticSearch); otherwise, they will likely be different values.
  - [ ] Links in the header menu and footer work
- [ ] Verify CSS changes work across browsers
  - [ ] IE 11
    - [ ] on AdminLan
    - [ ] on Windows
    - note for css on IE (VirtualBox): You may have to manually clear the IE cache.
  - [ ] Firefox latest
    - [ ] on Mac
    - [ ] on AdminLan
  - [ ] Chrome Latest
    - [ ] on Mac
    - [ ] on AdminLan
  - [ ] Safari
  - [ ] Opera
  - [ ] Confirm supported browser docs: [Supported Browsers](https://github.com/cedardevs/onestop/wiki/OneStop-Client-Supported-Browsers)
- [ ] Use chrome devtools mobile view to check how it looks on mobile devices and custom dimensions.
  - rotate to landscape views
- [ ] General page responsiveness (adjust window size between large and small)
  - [ ] Does landing page adjust gracefully?
  - [ ] Do header and footer elements maintain a reasonable placement in the page layout? 
  - [ ] If all keyword categories are expanded on search page, do they stay visible (push footer down without clipping)? 
  - [ ] Do result cards respond to page adjustments (proper flex behaviors)? 
  - [ ] Does an open collection detail view realign elements cleanly on each tab?

### Search Verification

#### Keywords

  - [ ] From landing page, click 'Weather' in Search By Topic. Results count is 25. Confirm clicking `Show More Results` button loads 20 additional results, after 1 click button disappears and section header states 'Search Results (showing 25 of 25)'
  - [ ] All cards show thumbnail images or black overlay in event image is slow to load/not available (external service; either of these are okay)
  - [ ] Keywords Data Theme shows:
    - Agriculture (1)
    - Atmosphere (15)
    - Biological Classification (1)
    - Biosphere (1)
    - Climate Indicators (1)
    - Cryosphere (1)
    - Oceans (23)
    - Spectral/Engineering (1)
  - [ ] Confirm keyword labels are rendered and functioning accurately:
    - Drill down through Data Theme, verifying labels match 'Atmosphere' > 'Atmospheric Winds' > 'Surface Winds' > 'U/V Wind Components'.
    - Select keyword above. Tag above collection cards reads 'U/V Wind Components'.
    - Open collection card. Verify tag appears as 'U/V Wind Components' in 'Themes' section.
    - Back to Keywords, confirm 'Anemometers' and 'MOCNESS Plankton Net' under 'Instruments' category have correct capitalization.
    - Select both in facet menu. Confirm string format is consistent in tags.
    - Open collection card and confirm format again under 'Instruments' category.
    - Look for last `search` request in browser dev tools. Confirm request payload is: 
{"queries":[{"type":"queryText","value":"weather"}],"filters":[{"type":"facet","name":"science","values":["Atmosphere > Atmospheric Winds > Surface Winds > U/V Wind Components"]},{"type":"facet","name":"instruments","values":["ANEMOMETERS","MOCNESS > MOCNESS Plankton Net"]}],"facets":true,"page":{"max":20,"offset":0}}

#### Time Filter (Temporal)

- [ ] Overlapping Allowed
    - Start with a fresh search by searching 'Tutuila' on Landing Page -- 4 results returned
    - In time filter, set start to any day in 2010 and apply -- now 1 result, 'Tutuila, American Samoa [...]' (AKA Return data covering anytime after {day}, 2010)
    - Clear time filter (X button) and initiate new search again -- back to 4 results
    - Apply new time filter by selecting end to any day in 1990 and apply -- 3 result, 'Tutuila, American Samoa [...]' (AKA Return data covering anytime before {day}, 1990)
- [ ] Overlapping Restricted
    - TBD
- [ ] Paleo Dates
    - TBD

#### Location Filter (Spatial)

- [ ] Rendering across dateline
    - Search `"southern alaska coastal relief"` -- 1 result returned. 
    - Inside collection summary tab, bounding coordinates read: 'Bounding box covering 170°, 48.5°, -130°, 66.5° (W, N, E, S).' 
    - Map image shows enclosed area of Alaska.
- [ ] Rendering across prime meridian
    - Search `mediterranean` -- 17 results returned.
    - Open GHRSST ODYSSEA collection (should be second result). Bounding coordinates read: 'Bounding box covering -18.5°, 30°, 36.5°, 46.5° (W, N, E, S).'
    - Map image shows enclosed area of Mediterranean region in Europe.
- [ ] Searching by geometry
    - Search `water` -- 351 results returned.
    - Using map filter, draw a bounding box over the Mediterranean region and initiate new search -- 32 results returned.
    - In bounding box text fields, enter: -32,-1,120,60 -- 32 results returned
    - Apply 'Exclude Global' filter -- 10 results returned

#### Collection View

- [ ] Confirm url changes to collections/details/UUID
- [ ] search for ghrsst
  - confirm collection has no "matching files" tab and reports 0 total files on the summary view
  - summary tab displays bounding box
  - shows DSMM rating
- [ ] search for co-ops
  - confirm first result has "matching files" tab and reports 22 total files on the summary view
  - no end date displays as "[start] to Present"
- [ ] search for weather
  - first result has start and end date (2007-10-13 to 2016-02-14)
- [ ] search glacier
  - first result has point geometry on summary tab (Point at -49.815°, 69.222° (longitude, latitude))
  - themes has a show all link
  - only one instrument listed (no show all link)
- [ ] search suvi
  - No spatial bounding provided.
  - videos tab exists
  - DSMM not available
  - themes has only 3 keywords, and no show all link
  - instrument and platforms both say 'none provided'
- [ ] the search above for weather with U/V Wind Components keyword lists 'show all' for instruments as well
  - tip: paste in the query q=weather&f=science:Atmosphere%20%3E%20Atmospheric%20Winds%20%3E%20Surface%20Winds%20%3E%20U%2FV%20Wind%20Components

Data we should add to the test set:
- [ ] No time range (in normal fields) / Paleo date (is no dates at all even possible?)
- [ ] no spatial bounding or thumbnail

Description Tab
- [ ] Thumbnail image (most everything has these)
- [ ] No thumbnail image but spatial bounding available
  - search Nikolski, the 2nd result should have a map only, in both collection result card and description tab
- [ ] Results with no spatial bounding & no thumbnail show world map
  - TBD?
- [ ] Description 

Matching Files Tab
- [ ] Map rendering & data types
    - Search `ghrsst viirs ACSPO`. 2nd result should be "GHRSST GDS2 Level 2P Global Skin Sea Surface Temperature from the Visible Infrared Imaging Radiometer Suite (VIIRS) on the Suomi NPP satellite created by the NOAA Advanced Clear-Sky Processor for Ocean (ACSPO) (GDS version 2)"
    - Under Matching Files tab, multiple granules with a variety of bounding boxes appear. Confirm in search request total count in 29.
    - Access Protocols show Download, FTP, OPeNDAP, THREDDS and Web
- [ ] Filtering granules -- time
    - NOTE: this time filter will fail because we're no longer searching the flattened granules, and unconstrained end dates are a known issue with how we filter time
    - Search `co-ops`
    - Open collection and go to 'Matching Files' tab. Search request shows 22 total granules matching.
    - Apply time filter to search, filtering between 2016-12-01 and 2016-12-31. 
    - TBD for finishing granule view (current granule search always drops filters): Open collection and go to 'Matching Files' tab again. Search request now shows 10 total granules matching.
- [ ] Filtering granules -- space
    - Follow first two steps from above.
    - Apply spatial filter to search with a bounding box enclosed around Hawaii.
    - Open collection and go to 'Matching Files' tab again. Search request now shows `TBD` total granules matching.

Access Tab
- [ ] Confirm 3 rows in table of this tab -- Information, Download Data, and Distribution Formats


### Error conditions

#### Text Search Errors

- [ ] entering with a blank text search field will result in an error message
- [ ] starting a search with an asterisk '*' or question mark '?' will result in a corresponding error message
- [ ] using an escape character \\ in the search field will result in a parsing error

#### Spatial Search Errors

- [ ] entering invalid bounding box coordinates, for example, West: -191, South: 90, East: 90, North: 90, will result in a relevant error message upon hitting the "Apply" button
- [ ] leaving coordinates blank, for example, West: -180, South: *empty*, East: *empty*, North: *empty*, will result in a relevant error message upon hitting the "Apply" button
- [ ] entering a word 'foo' instead of a value

### Accessibility and 508 compliance

- [ ] Run Chrome plugin WAVE (Web Accessibility Evaluation Tool) and check for errors on:
  - landing page
  - main site (search header, left filter menu, results view, details views, about page, help page)
  - 508 search page (to be removed)
  - 508 results page (to be removed)

- [ ] Run screen reader software in a Windows VM environment
  - TBD

## Code verification

- [ ] update libraries to the latest, if possible
- [ ] Run retire -p on client code [Retire JS](https://retirejs.github.io/retire.js/)
- [ ] OWASP - Run /gradlew dependencyCheckAnalyze --info
- [ ] Ensure that included images are compressed in the git repo
```