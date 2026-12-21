# Digital Calibration Exchange (DCX) - Schema

Digital Calibration Exchange (DCX) is a framework for the structured,
machine-readable exchange of calibration and measurement information.

DCX provides an activity-centred information model implemented using
XML Schema Definitions (XSD). It supports digital calibration certificates,
measurement reports, calibration requests, and related workflows.

The information model connects measurement results with quantities,
units, uncertainties, equipment, references, methods, and metrological
traceability information. By explicitly representing these relationships,
DCX enables consistent interpretation, automated processing, and
interoperability across different measurement domains and software systems.

See [youtube-video](https://youtu.be/AmXMWAHjakw?si=YfBZGYMpwEbmlWBz) and read details on data model and usage in the article [Activity-centred data model for digital calibration certificates, test reports, and related data and exchange workflows](https://zenodo.org/records/24589989)

## Project Origins

DCX was initially forked from the [PTB Digital Calibration Certificate (DCC) project](https://www.ptb.de/dcc/), but has since developed independently, adopting a fundamentally different, activity-centred information model and XML schema architecture. The project is primarily developped by employees from [DFM - Danish National Metrology Institute](https://dfm.dk/) with input from partners in the [TC-IM 1448 WG1+2 groups](https://www.euramet.org/research-innovation/search-research-projects/details/project/development-of-digital-calibration-certificates) and in [DANIAmet-MI](https://www.daniamet.dk/dcc). 

## Key Features

- **Activity-centred data model:** Measurement activities connect results
  with their metrological context.
- **Machine-readable XML:** Structured representation and validation
  of calibration and measurement information.
- **Metrological consistency:** Explicit representation of quantities,
  units, uncertainties, references, and traceability.
- **Interoperability:** Supports automated exchange and processing of
  measurement information between independent systems.
- **Common framework:** Supports calibration requests, certificates,
  measurement reports, and related digital workflows.

## Repositories

The DCX framework is maintained across three GitHub repositories:

- **[DCX (This repository)](https://github.com/TC-IM-1448/DCX)**  
  XML Schema Definitions (XSD) implementing the DCX information model
  for calibration requests, certificates, and templates.

- **[DCX-XSLT](https://github.com/TC-IM-1448/DCX-XSLT)**  
  XSLT stylesheets for transforming DCX XML documents into
  human-readable representations.

- **[DCX_EXAMPLES](https://github.com/TC-IM-1448/DCX_EXAMPLES)**  
  Example DCX XML documents demonstrating the use of the schemas.

## Development and Contributions

DCX is under active development to support digitalisation and
interoperability in metrology.

Feedback, suggestions, and contributions are welcome through
the GitHub repositories or by direct contact to Søren R. Kynde (srk@dfm.dk), or David Balslev-Harder (dbh@dfm.dk)