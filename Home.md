# What is Gangplank?

This project is a child of the open data community in Sheffield, UK and specifically a project of the [http://betterwithdata.co/ Better with Data Society].

The project initially was borne of three specific observations.

1. That the marketplace for "open data publishing platform" seemed to be [at the time] populated with closed source toolsets and pay-for cloud hosting. It seemed strange to us, as a community, that we would be unable to interact with the system for publishing open data as an open thing in its own right. Therefore, the first aim of Gangplank was to be a community owned and maintained tool comparable to Redbridge, Socrata, etc. 

2. The existing tools don't leverage new/leading edge technologies well. This observation was made before Socrata added an ElasticSearch adapter to the product. Initially, ES formed the very core of the Gangplank storage mechanism [ES is a document oriented inverted index system based on the Apache Lucene library, it's schema free nature makes it a good substrate for an open data repository].

3. Existing tools tend to treat each uploaded artefact like a discrete chunk - in essence they are aggregations of heterogeneous blobs. Any semantic processing or intermediate graphs tend to be deferred to the data users. In particular, very little effort is put into filters which clean and homogenise data at submission time. A core goal of gangplank is to make uploaded artefacts semantically homogeneous. In essence, if 2 local authorities upload an "Expenses report" with different column headings and possibly different properties, Gangplank sees it as a core role to orchestrate a common schema and track the transformations needed to turn those heterogeneous "Expense Reports" into a set of tuples using a single homogeneous ontology. A goal is to be able to remember such transformations and suggest / apply them when future datasets are uploaded - reducing the friction of publishing semantically homogeneous open data.
