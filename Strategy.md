**Purpose**

* Migrate data from or to Dataverse via it's API
* Process Dataverse metadata: manipulate, export, import, convert,
* Connect other software to Dataverse: Microservices, Jupyter notebooks,
* Save time:
  * 1 Dataverse:
  * 1 Dataset:
  * 1 Datafile:
* Better understanding of your metadata and data processes, requirements and practices through a clearly structured workflow.
* Microservices
* Validate Metadata for Dataverse validity
* Enrich Dataverse metadata

**Scope**

* API wrapper
* metadata data model: Dataverse, Dataset, Datafile
* connectors: Dataverse Upload JSON, Dataverse Download JSON, CSV, DDI XML, GESIS DSpace JSON, BagIt etc.

**Target Audience**

People who work with Dataverse:
* DevOps
* Developers
* SysAdmins
* Technicans

Personas:
* DevOps engineer who upgrades Dataverse instance
* DevOps engineer / SysAdmin, who needs to setup new Dataverse
* Technician, who should migrate data from any source into Dataverse together with other team members
* Dataverse developer, who wants to test installation

**Future**

* pipeline
* oaistree
* pdvtree

**Solutions**

* Tests with pytest, tox on travis-ci
* Test coverage at coveralls.io
* Online Documentation with Sphinx
* Virtual environment with Python 3 venv
* Publishing and issue tracking at GitHub. Integration with coveralls.io and Travis-CI.
* Dataverse Version 4.18.1 for development and testing.

**Strength**

* Easy extendible
* open source
* tested and documented
* upload data and metadata automatically

**Funding**

Income streams

* data migrations: 
  * from Nesstar to Dataverse
  * from DSpace to Dataverse

Possible Sources:

* EU projects
* Instutitions: IQSS, ODUM, DANS, CDCC??
