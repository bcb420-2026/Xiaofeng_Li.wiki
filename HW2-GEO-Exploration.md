## 1. Summary
- add notebook into the repo
- go over the GEO

## 2. Bookdown notebook
```{bash}
git remote add external https://github.com/bcb420-2026/Exercise_Finding_Expression_data.git
git subtree add --prefix=in_class_exercises/using_geometadb external main --squash
bookdown::render_book(".")
```
output in `/home/rstudio/projects/Xiaofeng_Li/in_class_exercises/using_geometadb/docs/index.html`

## 3. Setting up GEOmetadb

This section explains how to prepare the GEOmetadb environment so that GEO metadata can be queried programmatically from R using SQL. The goal is to move away from manual browsing of the GEO website and toward reproducible, scriptable dataset discovery.

### 3.1 Install packages

The core package used is **GEOmetadb**, which is a Bioconductor package. It provides access to a local SQLite database containing a snapshot of GEO metadata.

Required packages include:
- GEOmetadb: interface to the GEO SQLite database
- DBI: standard R interface for databases
- RSQLite: SQLite backend for DBI
- tidyverse or base R tools for data manipulation

Typical installation workflow:
- Install BiocManager if not already installed
- Use BiocManager to install GEOmetadb and dependencies

The key point is that GEOmetadb does not query GEO live. It relies on a local database file that must be downloaded separately.

### 3.2 Get the SQLite database

GEOmetadb uses a pre-built SQLite database file, usually named something like `GEOmetadb.sqlite`. This file contains tables derived from GEO records, including platforms, samples, and series.

Important details:
- The database file is large
- It represents a snapshot of GEO at a specific time
- You are responsible for updating it if you need more recent data

The database is downloaded from Bioconductor-hosted resources or GEOmetadb documentation links and stored locally on disk.

Conceptually:
- GEO website → parsed metadata → SQLite tables
- You query the SQLite file, not the website

### 3.3 Connect to the database

Once the SQLite file is available locally, you connect to it using DBI.

Key ideas:
- A database connection object is created in R
- All queries go through this connection
- The connection persists across multiple queries

Typical steps:
- Use `DBI::dbConnect()` with the SQLite file path
- Store the connection in an R object
- Close the connection when finished

This step is crucial because it enables SQL-style querying directly from R scripts, making dataset selection reproducible.

### 3.4 Explore tables and fields

Before writing meaningful queries, you need to understand the schema of the GEOmetadb database.

This subsection focuses on exploration rather than filtering.

Main tasks:
- List all tables in the database
- Inspect table schemas
- Identify relevant fields for later queries

Important tables commonly used:
- gse: GEO Series metadata
- gsm: GEO Sample metadata
- gpl: GEO Platform metadata
- gds: GEO DataSets (curated subsets)

Examples of useful metadata fields:
- organism
- platform technology
- submission date
- title and description text
- supplementary file information

The emphasis is on learning how GEO concepts map to relational tables and how joins may be required to combine information across tables.

At the end of this section, you should be able to:
- Understand the structure of the GEOmetadb database
- Know which tables contain the metadata you care about
- Write simple SQL queries to inspect GEO contents