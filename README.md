# Overview

This repository contains a Digital Humanities project developed for the **Text Encoding (Codifica di Testi)** course at the University of Pisa.

The project consists of the creation of a TEI-encoded digital edition of a collection of WWI-era historical postcards. The postcards were manually transcribed, described, and structured according to the **Text Encoding Initiative (TEI) guidelines**.

The encoded corpus describes both the physical objects and their textual content, including images, transcriptions, metadata, correspondence information, and people involved.

The goal of the project is to demonstrate how a historical source can be transformed into structured, machine-readable data and published through an XML-based workflow:


*TEI XML* → *Validation* → *XSLT Transformation* → *HTML Publication*

![TEI XML to XSLT to HTML pipeline for postcard 7694-180](docs/pipeline.png)

The expected result is a browsable web edition of the postcards, where each postcard can be explored through:

- Front and back images;
- Transcribed text;
- Technical metadata;
- Interactive navigation.


## Structure 

```
├── data/
│   ├── postcards.xml       # Manually encoded TEI corpus
│   ├── tei_all.dtd         # TEI DTD validation schema
│   └── img/                # postcard images
│
├── transform/
│   └── tei-to-html.xsl     # XSLT 2.0 transformation
│
├── web/
│   ├── index.html          # Generated output
│   ├── css/
│   └── js/
│
├── docs/
│   └── pipeline.png        # README preview image
│
└── README.md
``` 

### Generated files

**`web/index.html` is generated from the TEI XML source using XSLT.**

Changes should be made in `data/postcards.xml` and `transform/tei-to-html.xsl`
rather than editing the generated HTML directly. `web/css` and `web/js` can be edited.

## Requirements

- Java 11+
- Saxon HE 10.3 (included with the repository)
- Xerces XML Parser (included with the repository)

## Usage
This repository includes the tool used for XML validation and HTML generation (Xerces and Saxon) at the version used at the time of original development.

1. **Validate the TEI XML**

    The XML document can be validated against the TEI DTD using **Xerces**.

    ```
    java -cp "xerces/*" sax.Counter -v data/postcards.xml
    ```
    A successful validation confirms that the document follows the structure and element definitions declared by the TEI DTD.


2. **XSLT/HTML transformation**

    The transformation is performed using **Saxon HE** (XSLT 2.0 processor).

    ```
    java -jar saxon/saxon-he-10.3.jar -s:data/postcards.xml -xsl:transform/tei-to-html.xsl -o:web/index.html
    ```
    The generated `index.html` contains the web representation of the TEI corpus.

## Technologies
- **XML**
- **XSL / XSLT 2.0**
- **DTD validation**:
  - TEI (*Text Encoding Initiative*)
  - Xerces
  - Saxon HE
- Front-end technologies:
  - HTML5
  - CSS3
  - JavaScript (*jQuery & Flickity libraries*)

 > Minimal CSS and JavaScript have been added to improve the presentation and usability of the web edition; however, **the primary focus of the project is the use of XML and XSL technologies**.  


## Architecture 

- TEI XML contains the manually created encoding of the historical postcard collection;
- DTD validation ensures structural consistency with the TEI vocabulary;
- XSLT transforms the encoded corpus into HTML;
- CSS and JavaScript provide the user interface and interaction.

## Notes
- The postcard texts are written in Italian; therefore, the web edition and data presentation are also provided in Italian.
- **The project was originally developed in June 2021** by *Christian Attanasio* and *Michele Fatticcioni*. The main outcome of the project was the creation of the TEI encoding of the postcard collection and the related XML publishing workflow. 
  - In *August 2026*, a minor refactor was carried out by *Christian Attanasio* to improve repository structure and maintainability.
- This repository was created exclusively for the Text Encoding exam and is intended solely for *educational and demonstrative purposes*. 

## Credits

Originally developed by:
- Christian Attanasio
- Michele Fatticcioni *(Thank you for going through this with me)*

Course:
- Text Encoding (Codifica di Testi), University of Pisa

