This wiki provides documentation on how to set up the LCG Extractor for your game, and how to operate the Database Extractor and Image Fetcher plugin.

### Usage

The LCG Extractor is an OCTGN game developer tool to read card data from an online card game database, and translate it into a form recognizable by OCTGN.

There are currently three components to the LCG Extractor:
* ExtractorUtils/DBGenerator - A library that extracts card data from a web-based json API, provides the card data for the DB Extractor and Image Fetcher.
* DB Extractor - An application for game developers to automatically generate and/or update OCTGN sets and card data.
* Image Fetcher - A deck editor plugin available for OCTGN users to automatically install card images for the game.

### Game Requirements

The LCG Extractor will interface with an online card game database utilizing a json-based API.  It was initially designed for the json data structure from www.thronesdb.com, and expanded for www.fiveringsdb.com, so any other online card game database with a similar json data structure to these should be compatible.  Databases with a different json setup are not currently supported but we hope to make them accessible through future development.