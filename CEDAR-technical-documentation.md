## Quick Start Developer Guides 
* [CEDAR Repository Model](https://metadatacenter.org/tools-training/outreach/cedar-template-model). This document describes the CEDAR repository model, which defines the representation of all CEDAR metadata artifacts, such as templates, elements, fields and the metadata instances themselves. A quick introduction to this model can be found in [the following paper](https://metadatacenter.org/open-repository-model-acquiring-knowledge-about-scientific-experiments). 
* [CEDAR Metadata Instances](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-Template,-Element,-and-Field-Instances). Description of programmatically creating CEDAR template, element and field instances.
* [CEDAR Templates, Elements and Fields](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-Template,-Element,-and-Fields). Description of programmatically creating CEDAR templates, elements and fields.
* [Getting Started with CEDAR REST APIs](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-REST-APIs). Instructions for interacting with CEDAR REST services
* [Processing CEDAR Metadata Instances](https://github.com/metadatacenter/cedar-docs/wiki/Processing-CEDAR-Template-Instances). Examples of how JSON Schema-based code generation tools can be used to read and write CEDAR metadata instances.

## User Guides
* [CEDAR User Guide](https://metadatacenter.github.io/cedar-manual/). (_In progress_) This is the main user guide for the CEDAR system.
* [CEDAR Value Recommender](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-Value-Recommender). This short guide describes the steps to enable recommendations for templates and use them to quickly and accurately create new metadata.

## Other Documentation
* [BioPortal API documentation](http://data.bioontology.org/documentation). CEDAR uses BioPortal for all terminology services.
* [CEDAR Project Proposal](http://metadatacenter.org/tools-training/outreach/cedar-proposal-text)
* [CEDAR architecture diagram](https://github.com/metadatacenter/cedar-docs/blob/develop/diagrams/cedar_architecture/CEDAR%20Architecture.pdf)
* [CEDAR Revision History](https://github.com/metadatacenter/cedar-project/releases)

## Tools

General-purpose links to the tools that we use for developing our system.

### Team collaboration tools

(Links are to our the general site. See the Team page for links to our accounts.)
* [ZenHub](https://zenhub.com/). Used for tracking all CEDAR development tasks.
* [GitHub Developer Wiki](https://github.com/). Developer-centric CEDAR wiki.
* [Box](https://box.com/). Used for discussions, meeting minutes and document exchange
* [Google Drive](https://drive.google.com/). Used for document authoring; completed documents are transferred to Box, public documents are made visible to all via Google Drive.
* [Slack](https://slack.com/). Used for development discussions
* [Basecamp](https://basecamp.com/). Used for communication with external collaborators.

### Development Stack
#### IDEs
* [IntelliJ](https://www.jetbrains.com/idea/)
#### Programming Languages & Development Frameworks
##### Front-End
* [Javascript](https://en.wikipedia.org/wiki/JavaScript), [HTML](https://en.wikipedia.org/wiki/HTML), [CSS](https://en.wikipedia.org/wiki/Cascading_Style_Sheets)
* [AngularJS](https://angularjs.org/)
##### Back-End
* [Java](https://www.java.com/)
* [Dropwizard](http://www.dropwizard.io/)
#### Databases and NoSQL Datastores
* [MongoDB](https://www.mongodb.com/)
* [Neo4j](https://neo4j.com/)
* [MySQL](https://www.mysql.com/)
* [Redis](https://redis.io/)
#### Other Software
* [Elasticsearch](https://www.elastic.co/products/elasticsearch) (Search Engine)
* [Nginx](https://www.nginx.com/) (HTTP Server)
* [Keycloak](http://www.keycloak.org/) (Identity and Access Management)
* [OmniGraffle](https://www.omnigroup.com/omnigraffle) (Diagrams and Graphics)
* [StarUML](http://staruml.io/) (UML Diagrams)

## Git: Documentation, Code, Models, Issues

### Documentation

Publicly available documentation about the project. 

* [Metadatacenter Developer Documentation](http://metadatacenter.github.io/). Main GitHub entry point for developer documentation
* [CEDAR Git Workflow](https://github.com/metadatacenter/cedar-docs/wiki/CEDAR-Git-workflow). The CEDAR development team uses the Git-Flow model

### Code

* GitHub repositories (note more repositories are available than listed here)
 * [cedar-docs](https://github.com/metadatacenter/cedar-docs): Configuration and development-related documents.
 * [cedar-template-editor](https://github.com/metadatacenter/cedar-template-editor): A Web application for creating and filling in Metadata Templates
 * [cedar-template-server](https://github.com/metadatacenter/cedar-template-server): CEDAR server to manage Metadata Templates, Metadata Template Elements, and Metadata Template Instances

### Issues

CEDAR issues are tracked in each of the above repositories. To get an overview, you'd want to look at our Agile display of those issues, using the recommended ZenHub software.
* [Agile task board](https://app.zenhub.com/workspaces/cedar-project-56cb88f7058479ba5b2fc375/board?repos=52025545,59515602,56286254,70191887,70201853,37734894,34915092,89640874,93083205,34915164,69499697,62244194,72670434,167904261,96344139,66564750,161711911,158441172,50546651,53078057,50542504,176319476,50546981,73212885,82958866,37497624,50546522,52623362,44196962,52831704,80469574,54140143,157763271), _ZenHub_, synced with GitHub issues

## Information Specifications and Related Resources

More information about the information model specifications we've applied.

### JSON Schema and JSON-LD

JSON Schema and JSON-LD are used extensively in CEDAR.

* [Understanding JSON Schema (book)](https://stanfordmedicine.box.com/s/60qwarvlr34wj5o1lhhzk1hzqghgqu01)
* [JSON-LD Playground](http://json-ld.org/playground/index.html)
* Validators 
 * JSON validator (online): http://jsonlint.com
 * JSON validator (Python, command line): http://deron.meranda.us/python/demjson/
 * JSON Schema validator (online): http://jsonschemalint.com/draft4
 * JSON Schema validator (Python, command line): http://python-jsonschema.readthedocs.org/en/latest/validate
* Viewers
 * Online JSON viewer: http://jsonviewer.stack.hu

### RDF
Interoperation with RDF and Linked Open Data is a core CEDAR goal.

* [EasyRDF Online Converter](http://www.easyrdf.org/converter)
* [RDF to graph representation](http://rhizomik.net/html/redefer/rdf2svg-form/)

## HOW-TOs
* [How to extract an ontology branch using ROBOT?](https://github.com/metadatacenter/cedar-docs/wiki/How-to-extract-an-ontology-branch-using-ROBOT%3F)

## Collaborating and Related Websites

* [CEDAR](http://www.metadatacenter.org)
* [BioPortal](http://bioportal.bioontology.org)
* [Immport](https://immport.niaid.nih.gov)
* [ISA Tools](http://isatab.sourceforge.net)
* [Stanford University Libraries](http://library.stanford.edu/)