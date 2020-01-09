In addition to providing deployments of OGC API and STA based on existing open source solutions, a simple prototype of the OGC API should be created that provide simplified features. Some relevant thoughts:
* While the formal INSPIRE Data Specifications require the use of complex features, work has been done on evaluating the usefulness of providing at least some themes using simple features [1]. More detail on the Page on "Repository for action 2017.2 on alternative encodings": [https://github.com/INSPIRE-MIF/2017.2](https://github.com/INSPIRE-MIF/2017.2)
* Initially, the data model could be driven by the database as follows:
  * Collection Name is the name of the DB table
  * Attribute Name is the name of the DB column
* Ideally, in a 2nd phase, it would be possible to define aliases for collection and attribute names via a configuration file



[1]: Complex features utilized nested data structures. Simple features consist of a geometry and a flat list of attributes. Often provided in the form of a ShapeFile, whereby the attributes are contained in an integrated excel table