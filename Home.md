# Salish Sea monitoring, modeling, mapping, & more

## Monitoring efforts

### US - Puget Sound monitoring
* [Puget Sound Vital Signs](https://vitalsigns.pugetsoundinfo.wa.gov/) (suites of indicators, updated annually)
* [Puget Sound Metrics](https://www.nanoos.org/products/ps_metrics/home.php) (oceanographic dashboard with weekly updates relative to climatology)
* [PSEMP](https://www.psp.wa.gov/PSEMP-overview.php)
* [Community science initiatives](https://github.com/salish-sea/.github/wiki/Community-science-projects#community-scientists-monitoring-the-salish-sea-in-near-real-time)

### Canada - BC monitoring
* Georgia Strait Alliance?
* [Community science initiatives](https://github.com/salish-sea/.github/wiki/Community-science-projects#community-scientists-monitoring-the-salish-sea-in-near-real-time)

### Observing systems
* [OOI](https://oceanobservatories.org/) NSF
  * Regional Cabled Array](https://interactiveoceans.washington.edu/about/regional-cabled-array/) off Oregon to Juan de Fuca plate boundaries
* [IOOS](https://ioos.noaa.gov/) NOAA
  * Northwest U.S. -- [NANOOS](https://ioos.noaa.gov/regions/nanoos/)
* [ONC](https://www.oceannetworks.ca/) - Ocean Networks Canada


## Modeling efforts

### Hydrodynamic models
  * [LiveOcean](https://faculty.washington.edu/pmacc/LO/LiveOcean.html) (UW, Parker MacCready) [Github account parkermac](https://github.com/parkermac?tab=repositories)
  * [Salish Sea model](https://ssmc-uw.org/) (Ecology/PNNL/UW-Tacoma, Tarang Khangaonkar, et al.) accounts for freshwater input from 68 rivers and pollutant fluxes from 99 outfalls
  * [SalishSeaCast NEMO Model](https://salishsea.eos.ubc.ca/nemo/) (UBC, Susan Allen, et al.) [Github org SalishSeaCast](https://github.com/SalishSeaCast)
  * [SSCOFS model](https://tidesandcurrents.noaa.gov/ofs/dev/sscofs/sscofs_info.html) (NOAA; operational 2024)
  * [Ocean Connect](https://oceanconnect.ca/) (CIOOS Pacific and the Hakai Institute) [Data sources](https://oceanconnect.ca/docs/data_sources/)

See also [hydrodynamic and ecosystem model domain extents in the Acartia wiki](https://github.com/salish-sea/acartia/wiki/1.-Context-for-SSEMMI-&-Acartia#spatial-boundaries-related-to-acartia) (lat/lon bounds & images)

### Ecosystem models
  * [Atlantis Model for Puget Sound](https://hmorzaria.github.io/psatlantismodelupdates/) Hem Morzaria, based on Australian [Atlantis Ecosystem Model Framework](https://research.csiro.au/atlantis/) (closed source) | [Azure set-up](https://github.com/hmorzaria/atlantis_azure) | [PS parameters repo](https://github.com/hmorzaria/psatlantismodel) | [NOAA tech memo](https://repository.library.noaa.gov/view/noaa/40463), April, 2022 ]
  * Strait of Georgia ecosystem model (EcoSim? open source?)
    * 2013: [Priekshot et al.](https://www.sciencedirect.com/science/article/abs/pii/S0079661113000621)
    * 2019? [Strait of Georgia Ecosystem Research Initiative](https://www.dfo-mpo.gc.ca/science/oceanography-oceanographie/georgia-georgie/index-eng.html)

### Animal movement models

**Cetacean movement modeling**

Whale "math" resources! These tools can help forecast how a cetacean may move through the Salish Sea, and therefore when and where it may be encountered next...

1. [Salish Sea travel time spreadsheet]() (Google sheet; metric units; input any decimal speed in km/hr, but currently assumes 6-7 km/h for both SRKWs and Bigg's killer whales)
![Screenshot 2025-02-06 at 1 21 49 PM](https://github.com/user-attachments/assets/90a7c76c-b41f-4a18-9242-f362a5c471d5)

2. [SpyHopper.ca](https://spyhopper.ca/) "Whale math" travel time tool (map layer; nautical units; input speed in knots with three choices: slow=3, ave.=4.5, or fast=6 [5.5, 8.3, 11.1 km/h, respectively])
![Screenshot 2025-02-06 at 1 00 08 PM](https://github.com/user-attachments/assets/4c92477b-534b-4a6c-864a-5fec9e96f56f)

3. [HALLO project](https://orca.research.sfu.ca/)'s forecast models for SRKW movement (Peter Thompson in 2024-5; [Teng-wei Lin in 2023-25](https://orca.research.sfu.ca/applications/forecast-models/) (2024-25) | [Marine Randone's web page](https://www.sfu.ca/~mrandon/SRKW_project.html) and [publication](https://esajournals.onlinelibrary.wiley.com/doi/10.1002/ecy.3718) (2022))

* Other species?
  * Anything for humpbacks in the Salish Sea? (since they are most commonly struck within Puget Sound)
  * Harbor seals (e.g based on telemetry tag observations?)
  * Porpoise distribution probability model based on zooplankton layers of the oceanographic models?
 
* Habitat models
  * Humpback density surfaces from ERMA
  * Sounder gray whales?
  * Atlas of pinniped haulouts?

* Integrated models & frameworks
  * [Puget Sound Integrated Modeling Framework](https://www.pugetsoundinstitute.org/about/pugetsoundmodeling/) launched in 2022 by PSI/UW to link [VELMA (land management)](https://www.epa.gov/water-research/visualizing-ecosystem-land-management-assessments-velma-model), Salish Sea (circulation), and Atlantis (ecosystem) models. This [intro video](https://www.youtube.com/watch?v=0LXSBUeBIo4) suggests that it includes an effort to incorporate a `human dimensions model` to predict human well-being from environmental outcomes (salmon, orcas, green-spaces) through metrics for health, economic vitality, & equity.
  * [European (Dutch, 2022) framework: noise impacts on marine mammals](https://www.noordzeeloket.nl/publish/pages/198641/kec-4-0-cumulative-effects-underwater-noise.pdf)
<img width="739" alt="Screenshot 2024-10-16 at 12 22 11 PM" src="https://github.com/user-attachments/assets/bcbc9f77-776c-4e49-bc98-7684e9c95d19">

* Human population status & growth models
  * Most current population estimates:
    * SRKW range: ??
    * Salish Sea region: 9 million in 2019
    * Puget Sound: ??
    * Central Puget Sound: 4.3 million in 2020
  * Human population of the Salish Sea Region [GIS storymap](https://storymaps.arcgis.com/stories/05656372ce754061947d13840ba29393) ([Salish Sea Atlas](https://wp.wwu.edu/salishseaatlas/), Aquila Flower, 2021) -- 1990-2030:

<img width="1461" alt="Screenshot 2023-03-21 at 11 31 54 AM" src="https://user-images.githubusercontent.com/14044595/226707951-f032d5c0-1bdb-4bc9-a515-498b98ec0eb5.png">

  * Puget Sound Regional Council's Vision 2050 (30y projection from 2020) includes this plot of past and projected human population (and jobs) for counties in "central Puget Sound"-- 1970-2050:

<img width="1410" alt="Screenshot 2023-03-21 at 11 31 38 AM" src="https://user-images.githubusercontent.com/14044595/226707961-45a5a803-3f92-4166-9a40-c7f8fec2ad22.png">



## Mapping efforts

### Public sources of bathymetry data or map tiles?
  * [Project card for trans-boundary open bathy search/creation](https://github.com/orgs/salish-sea/projects/3/views/1?pane=issue&itemId=44072961)

### Shoreline imagery
  * [WA Dept. of Ecology aerial photographs](https://apps.ecology.wa.gov/shorephotoviewer/Map/ShorelinePhotoViewer)
  * [Google street-view for Puget Sound](https://arcgis.earthviews.com/home.html) ([contact form](https://earthviews.net/contact-us/))

### Marine Protected Areas & spatial regulatory information
  * [Canadian regulations regarding marine mammal approach](https://www.dfo-mpo.gc.ca/about-notre-sujet/publications/infographics-infographies/marine-mammals-regs-mammiferes-marins-eng.html)
  * [MERS boater laws and safety](https://mersociety.org/education/laws-boater-safety/)
  * [Be Whale Wise](https://www.bewhalewise.org/)
  * [WDFW description of "No-go zone"](https://wdfw.wa.gov/fishing/locations/marine-areas/san-juan-islands) on west side of San Juan Island
  * [Quiet Sound](https://quietsound.org/admiralty-inlet-slowdown) (US slow down area in Puget Sound)
  * [ECHO](https://www.portvancouver.com/environmental-protection-at-the-port-of-vancouver/maintaining-healthy-ecosystems-throughout-our-jurisdiction/echo-program/projects/) (Canadian slow down areas and lateral offsets)

## More

* Wikis
  * [The Salish Sea on Wikipedia](https://en.wikipedia.org/wiki/Salish_Sea)
  * [Salish Sea wiki](https://salishsearestoration.org/wiki/Welcome_to_Salish_Sea_Restoration)
  * [Puget Sound wiki](https://pugetsound.fandom.com/wiki/Special:AllPages) (fish and other species, general info)
* Encyclopedias and Atlases
  * [Encyclopedia of Puget Sound](https://www.eopugetsound.org/)
  * [Salish Sea Atlas](https://wp.wwu.edu/salishseaatlas/)

