# What is Gangplank?

This project is a child of the open data community in Sheffield, UK and specifically a project of the [Better with Data Society](http://betterwithdata.co/) .

## Gangplank v1

The project initially was borne of three specific observations.

1. That the marketplace for "open data publishing platform" seemed to be [at the time] populated with closed source toolsets and pay-for cloud hosting. It seemed strange to us, as a community, that we would be unable to interact with the system for publishing open data as an open thing in its own right. Therefore, the first aim of Gangplank was to be a community owned and maintained tool comparable to Redbridge, Socrata, etc. 

2. The existing tools don't leverage new/leading edge technologies well. This observation was made before Socrata added an ElasticSearch adapter to the product. Initially, ES formed the very core of the Gangplank storage mechanism [ES is a document oriented inverted index system based on the Apache Lucene library, it's schema free nature makes it a good substrate for an open data repository].

3. Existing tools tend to treat each uploaded artefact like a discrete chunk - in essence they are aggregations of heterogeneous blobs. Any semantic processing or intermediate graphs tend to be deferred to the data users. In particular, very little effort is put into filters which clean and homogenise data at submission time. A core goal of gangplank is to make uploaded artefacts semantically homogeneous. In essence, if 2 local authorities upload an "Expenses report" with different column headings and possibly different properties, Gangplank sees it as a core role to orchestrate a common schema and track the transformations needed to turn those heterogeneous "Expense Reports" into a set of tuples using a single homogeneous ontology. A goal is to be able to remember such transformations and suggest / apply them when future datasets are uploaded - reducing the friction of publishing semantically homogeneous open data.

These three observations led to the building of a prototype tool capable of ingesting arbitrary artefacts (Through a plugin mechanism that initially only included .csv files via OpenCSV), passing column headings through a consolidation process that produced a transformation capable of turning files with different semantic and syntactic conventions into an agreed core scheme, and a storage engine capable of retrieving the the data either as the "file" unit (With reverse transforms to render the original uploaded artefact), or as an aggregated dataset - In essence allowing search/retrieve/visualisation over all "Expense reports" regardless of their source/schema/syntax. The primary access endpoint was the ES REST interface itself.


## Gangplank - next steps - What we learned - where we are going

The AirQuality plus project in sheffield has experimented with the Virtuoso triple store extensively and for large databases of observational values. Our intuition is that this technology is ready for the kinds of open data applications that we wish to build. In particular, the ability to sum, average and relate data in SPARQL queries represents a layer of processing well beyond that possible with the [Extremely fast] document retrieval capabilities of ES. 

Because Gangplank ultimately uses a pluggable service interface for publishing to it's backend datastore (And indeed, that interface is capable of acting as a facade for multiple back end repositories) we propose shifting the emphasis on the Gangplank storage engine from ES to Virtuoso. Whilst Gangplank will retain its ability to publish into an ES backend, the possibilities of publishing to an enterprise grade triple store with full remote-SPARQL capabilities are too great to ignore.

The storage of metadata mappings and crosswalks (The mappings of columns as they appear in datafiles and the internal predicates) seems to be a massive candidate for open data and semantic storage itself. Currently gangplank uses a JSON description of artefacts and source schemas/syntaxes. This should be replaced with predicates describing each (Probably based on extensions to RDFS). 

In essence this pushes the level of focus from the class-of-objects (Tables in relational parlance) to individual properties of resources (Predicates in the semantic parlance). This is particularly useful for open data publishing. As an example, look at the publishing of Industrial Process Permits. Each permit refers to an organisation (Who is granted the permit). In file-oriented open data publishing, it is tempting to have a class of object called "Industrial Permit". However, this fails to cleanly tie together an industrial permit with the organisation holding the permit. The same organisation is likely to appear in many other local authority datasets. A "File oriented" publishing scheme is likely to lead to the very silos of data that we hope to avoid with Open data publishing. A major challenge for open data researchers is co-referencing the same organisation appearing in many different data sets. We see gangplank, in essence, as a bridge between file-silos of data, and a rich interconnected repository of knowledge which genuinely starts to address the problems of open data publishing.

### Note on fingerprints

A quick note as I'm (ian) very guilty of abusing this term. When we're speaking about fingerprints of uploaded documents, what we're really talking about is detecting column headings in CSV files. We're really interested in automatically identifying local variations in datafiles and sharing transformations. Our hope is that by the time Sheffield, Rotherham and Doncaster have all added mappings from their local variations of "Industrial Permits" excel spreadsheets we have started to gather a picture of the different terms used in such files. Our hope is that if someone from Exeter then comes along and tries to upload an industrial permits file, we are able to detect that "This file looks like an industrial permits file", and suggest mappings to the user - in essence reducing the friction of publishing homogeneous data and exploiting a "Network effect" for metadata mappings.

We're also *very* interested in audit logs and information security. Usually, when we discuss fingerprints, we're talking about the "File fingerprints" above. We are, however, very interested in audit logs and user tracking.


![V1Flow](https://github.com/BetterWithDataSociety/Gangplank/raw/dev/images/GangplankV1Flow.png)