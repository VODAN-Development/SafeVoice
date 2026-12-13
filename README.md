# SafeVoice: Human Trafficking Source Information

## Description
**SafeVoice** is a data pipeline application that turns human trafficking incident reports into structured, checked RDF data. It is the SafeVoice FieldLab of the Humanitarian Data Space (HDS), built in the Data Science in Practice (DSIP) course at Leiden University. The 2025 team built the first version. The 2026 team (Nithin Raju, Peter van der Steeg, Juan Simonetti and Boles Boktor) rebuilt it around the shared HDS Common Data Model (CDM).

A report goes through these steps:

1. **Data entry UI:** a Streamlit form for logged-in sources. Records are immutable, and a correction is saved as a new version.
2. **Local store:** a SQLite database with encrypted sensitive columns, keyed record hashes and a hash-chained audit log.
3. **Cleaning:** type casting against the CDM schema, rounding of coordinates, and removal of what must not be kept.
4. **RDF mapping:** a YARRRML-style YAML mapping creates N-Triples that follow the HDS CDM and the SafeVoice extension.
5. **Validation:** the triples are checked with SHACL against the HDS shapes before they leave the app.
6. **Ingestion:** upload to an AllegroGraph repository, one named graph per user.

## Project Structure

```
SafeVoice/
├── app.py                      # Streamlit entry point
├── requirements.txt            # Python dependencies
├── .env.example                # Template for your local .env (never commit .env)
├── config/
│   ├── hds/                    # Copy of the shared HDS CDM (hds-cdm.ttl, hds-cdm-shapes.ttl)
│   ├── safevoice-extension.ttl # SafeVoice terms: Topic, archive string, ...
│   ├── safevoice-extension-shapes.ttl
│   ├── mapping_core.yml        # Mapping to the shared CDM
│   ├── mapping_application.yml # Mapping of the SafeVoice specific terms
│   ├── UI_drop_downs.csv       # Options of the drop-downs in the form
│   ├── Data_input_Schema.csv   # Input schema of the form
│   └── CDM - Human Trafficking Sources EEPA.csv
├── data/                       # raw, intermediate and processed files, created at run time
├── src/
│   ├── orchestrator/           # payload.py builds the payload, pipeline.py runs the steps
│   ├── cleaning/               # cleaner.py
│   ├── transform/              # mapper.py (YAML mapping to N-Triples)
│   ├── validation/             # shacl.py (SHACL check against the HDS shapes)
│   ├── storage/                # ingest.py (upload), check.py (connection check), admin.py (graph clean-up)
│   └── fdp/                    # metadata.py (draft FAIR Data Point metadata)
├── ui/                         # views, login (auth.py), encryption (secure.py), audit log, store (SQLite)
└── tests/                      # pytest tests
```

## Getting Started

### Prerequisites
* Python 3.13
* Access to an AllegroGraph repository (a cloud or local server)

### Installing

1. Clone the repository and open it:
   ```sh
   git clone https://github.com/VODAN-Development/SafeVoice.git
   cd SafeVoice
   ```
2. Create a virtual environment and install the packages:
   ```sh
   python -m venv venv
   venv\Scripts\activate          # Windows
   # source venv/bin/activate     # macOS / Linux
   pip install -r requirements.txt
   ```
3. Create your settings file. Copy `.env.example` to `.env`:
   ```sh
   copy .env.example .env         # Windows
   # cp .env.example .env         # macOS / Linux
   ```
   `.env` holds passwords and keys. It is in `.gitignore`. Never commit it, and never paste it in chat or documents.

### Step 1: AllegroGraph settings
Fill in these four lines of `.env`:
```
AG_BASE_URL=agraph.example.org     # host name only, without https:// and without /webview
AG_REPO=your_repository_name       # the repository name as shown in AllegroGraph
AG_USER=your_allegrograph_username
AG_PASSWORD=your_allegrograph_password
```
Optional: `AG_PORT` (default 443) and `SAFEVOICE_GRAPH_BASE` (the prefix of the named graph IRIs). The application does not create repositories. Set `AG_CREATE_REPO=true` only for the first-time setup of a repository you own.

Test the connection:
```sh
python -m src.storage.check
```
It checks the settings, a dry run of the pipeline, the connection and a test upload (the test triple is removed again). Fix the first step that says `FAILED`.

### Step 2: Create the database key and the integrity key
The app encrypts titles, narratives, correction reasons and the structured data in the SQLite database. It also protects each record with a hash, so a change made outside the app is noticed. Both need a key.

Generate the keys:
```sh
python -m ui.secure newkey
```
It prints two lines. Add them to `.env`:
```
SAFEVOICE_DB_KEY=...
SAFEVOICE_INTEGRITY_KEY=...
```
- `SAFEVOICE_DB_KEY` encrypts the sensitive columns. **If you lose it, the encrypted records cannot be read.**
- `SAFEVOICE_INTEGRITY_KEY` makes the record hashes keyed (HMAC), so someone who edits the database file cannot just recompute them.

Keep a backup of both keys somewhere safe and apart from the database file. Do not generate new keys for a database that already has data.

If you already have records from before the keys existed, run these once:
```sh
python -m ui.secure migrate    # encrypts rows that are still stored as plain text
python -m ui.secure sealhash   # turns the plain record hashes into keyed hashes
```
After `sealhash` you can set `SAFEVOICE_INTEGRITY_STRICT=true`. Then only keyed hashes count as valid.

### Step 3: Create the users
Only users listed in `.env` can log in. A password is never stored, only a salted PBKDF2 hash.

Create a user:
```sh
python -m ui.auth
```
Enter a username (lowercase letters, digits, `_` or `-`, at most 32 characters) and a password of at least 8 characters. The script prints a line like:
```
alice:pbkdf2_sha256$200000$<salt>$<hash>
```
Add it to `SAFEVOICE_USERS` in `.env`. Separate several users with commas, with no spaces inside an entry:
```
SAFEVOICE_USERS=alice:pbkdf2_sha256$200000$...,bob:pbkdf2_sha256$200000$...
```
The username is also the source ID of that user's data and the name of that user's graph in AllegroGraph.

Optional login settings:
```
SAFEVOICE_IDLE_MINUTES=30         # automatic logout after this much inactivity
SAFEVOICE_MAX_ATTEMPTS=5          # failed logins before a user is locked
SAFEVOICE_LOCKOUT_MINUTES=15      # how long the lock lasts
```
Every login attempt, submission and upload is written to the audit log (`data/audit/audit.log`, or the path in `SAFEVOICE_AUDIT_LOG`).

### Step 4: Run the application
```sh
streamlit run app.py
```
Log in with one of the users from Step 3.

### Testing
Run the tests:
```sh
python -m pytest -q
```
To try the whole path with made-up data, create synthetic records (they go through the normal route, including the upload):
```sh
python -m ui.mockdata --user alice --records 20
```
Use `--no-upload` to only create them. `--user` must be a user from `SAFEVOICE_USERS`. Every mock topic starts with `[MOCK]`.

### Other tools
```sh
python -m src.storage.admin graphs            # list the graphs in the repository and their sizes
python -m src.storage.admin drop-user NAME    # delete one user's graph (asks you to type the name)
python -m ui.resync --user NAME               # send stored records through the pipeline again
python -m src.fdp.metadata                    # write draft FAIR Data Point metadata to data/fdp/
```
After a change to the CDM or the mapping, drop the user's graph and run `ui.resync` for that user. The SQLite database stays the source of truth.

## Application Usage Guide (for sources)

This guide is for end users (sources) who submit reports.

### A. Submitting a New Report

1. **Log in and open a topic:** create a topic (a title and a description of at most 250 words) or open an existing one, then choose **New record**.
2. **Complete the form.** Only the incident description is required. Leave anything you do not know empty. The archive number, version, date and time, and who entered the record are added automatically.
   - **Incident:** reported date and time, the channel of information, domain, what happened, and who the victims are (each choice can have its own free text).
   - **People and roles:** the record author (the person logged in, unless you enter someone else), and optional lists of incident reporters, information sources and witnesses, each with an alias or short description and the basis of knowledge. Every entry is marked as sensitive.
   - **Journey:** a description, the last place of departure, the incident location and the detention location (with the nature of the shelter).
   - **Victims:** number in the group, split by gender, age ranges, nationalities, a description, and where the victims were when the incident was reported (reporting location and report detention location).
   - **Perpetrators:** the categories involved (each with a nationality and an optional name or alias) and a description.
   > **Tip:** Every place has a precision and a status. Coordinates are kept to three decimals. An optional address or name is marked as classified privacy sensitive, so queries can withhold it. Write non-identifying details only.
3. **Submit the report:** click **Submit Report** at the bottom of the page.
   > **Tip:** Submitted records are **immutable**. To correct an error, submit the record again with the correct information. It is saved as a new version of the same record.

   A message box shows the result. If the data is processed and saved, you get a **Success** message. If an error occurs, contact support and include the error message.

### B. Managing and Viewing Reports

1. **Navigate:** select **Manage Reports** in the sidebar.
2. **View your history:** a table lists the reports you submitted under your user name. Each shows its archive number, for example `001.002.001`.
3. **Filter:** open **Filter Records**, select a column (for example `victim_nationality`) and choose one or more values.

## SafeVoice specifics

SafeVoice builds on the central HDS Common Data Model (CDM). The record, incident, journey, location, person and
sensitivity terms live in the CDM (`config/hds/`, proposed to the HDS team). What is specific to SafeVoice lives in
the SafeVoice extension (`config/safevoice-extension.ttl`, shapes in `config/safevoice-extension-shapes.ttl`):

- **Topic** (`cdm:Topic`): a collection of records with a title and a description of at most 250 words (`cdm:hasRecord`, `cdm:topicNumber`).
- **Archive string** (`cdm:archiveString`): `TOPIC.RECORD.VERSION`, three digits each. A new topic is `002.001.001`, a new record in topic 001 is `001.002.001` and a new version of that record (a correction) is `001.002.002`. The record number restarts at 1 in every topic, and the version restarts at 1 for every new record. A string is never reused: the database refuses a second topic number, and a second record number and version within a topic. Topic, record and version are stored as separate numbers and the string is generated from them.
- **Roles:** the person logged in is the data entry operator (`hds:enteredBy`) and, unless another alias is entered, the record author (`hds:authoredBy`). Reporters (`hds:reportedBy`), information sources (`hds:hasInformationSource`) and witnesses (`hds:hasWitness`) are separate optional persons with a basis of knowledge.
- **Locations:** repeatable location assertions with a category (`hds:locationType`), precision, status and shelter. The journey end is split in an incident location and a detention location; the victims at the time of the report in a reporting location and a report detention location.
- **Sensitivity:** persons, addresses and perpetrator aliases carry `hds:sensitivity` (`SensitiveDataInstance` or `ClassifiedPrivacySensitiveDataInstance`).

### Competency queries

The model must answer these six questions (the same queries run against the HDS example data in the CDM repository):

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX cdm: <https://w3id.org/dsip/cdm/>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 1. Examine the records under a topic (topic: SafeVoice extension), with their archive string
SELECT ?topicNumber ?topicTitle ?archiveString ?recordNumber ?version ?enteredBy ?authoredBy WHERE {
  ?topic a cdm:Topic ; cdm:topicNumber ?topicNumber ; dcterms:title ?topicTitle ; cdm:hasRecord ?record .
  ?record cdm:archiveString ?archiveString ; hds:recordNumber ?recordNumber ; hds:recordVersion ?version .
  OPTIONAL { ?record hds:enteredBy ?enteredBy }
  OPTIONAL { ?record hds:authoredBy ?authoredBy }
} ORDER BY ?topicNumber ?recordNumber ?version
```

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 2. Examine the locations of incidents by their role (departure, incident, detention, reporting, ...)
SELECT ?incident ?type ?country ?region ?locality ?lat ?long ?precision ?status ?shelter WHERE {
  ?incident hds:hasLocation ?place .
  ?place hds:locationType/skos:notation ?type .
  OPTIONAL { ?place schema:addressCountry ?country }
  OPTIONAL { ?place schema:addressRegion ?region }
  OPTIONAL { ?place schema:addressLocality ?locality }
  OPTIONAL { ?place schema:latitude ?lat }
  OPTIONAL { ?place schema:longitude ?long }
  OPTIONAL { ?place hds:locationPrecision ?precision }
  OPTIONAL { ?place hds:locationStatus ?status }
  OPTIONAL { ?place hds:shelterType ?shelter }
} ORDER BY ?incident ?type
```

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 3. Examine the nationalities of victims
SELECT ?nationality (COUNT(DISTINCT ?incident) AS ?incidents) WHERE {
  ?incident hds:involves ?group .
  ?group a hds:VictimGroup ; hds:nationality ?nationality .
} GROUP BY ?nationality ORDER BY DESC(?incidents)
```

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 4. Examine the nationalities of traffickers (an alias is shown only when it is not classified privacy sensitive)
SELECT ?incident ?category ?nationality ?name WHERE {
  ?incident hds:involves ?group .
  ?group a hds:PerpetratorGroup .
  ?perpetrator dcterms:isPartOf ?group ; hds:perpetratorCategory ?category .
  OPTIONAL { ?perpetrator hds:nationality ?nationality }
  OPTIONAL { ?perpetrator dcterms:description ?name .
             FILTER NOT EXISTS { ?perpetrator hds:sensitivity hds:ClassifiedPrivacySensitiveDataInstance } }
} ORDER BY ?incident ?category
```

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 5. Examine the characteristics of human trafficking incidents
SELECT ?incident ?characteristic ?detail ?source WHERE {
  ?incident hds:incidentDomain hds:humanTrafficking ;
            hds:incidentCharacteristic ?c .
  ?c hds:characteristic ?characteristic .
  OPTIONAL { ?c dcterms:description ?detail }
  OPTIONAL { ?incident hds:informationSource/hds:sourceType ?source }
} ORDER BY ?incident ?characteristic
```

```sparql
PREFIX hds: <https://vodan-development.github.io/HDS-Centralized-Common-Data-Model/hds-cdm.ttl#>
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

# 6. Map the journeys on which incidents are reported (last place of departure and incident location)
SELECT ?incident ?reportedAt ?startLocality ?startLat ?startLong ?endLocality ?endLat ?endLong WHERE {
  ?incident hds:hasJourney ?journey .
  OPTIONAL { ?incident hds:reportedAt ?reportedAt }
  OPTIONAL { ?incident hds:hasLocation ?s . ?s hds:locationType hds:lastPlaceOfDeparture ; hds:associatedEventOrStage ?journey .
             OPTIONAL { ?s schema:addressLocality ?startLocality }
             OPTIONAL { ?s schema:latitude ?startLat }
             OPTIONAL { ?s schema:longitude ?startLong } }
  OPTIONAL { ?incident hds:hasLocation ?e . ?e hds:locationType hds:incidentLocation ; hds:associatedEventOrStage ?journey .
             OPTIONAL { ?e schema:addressLocality ?endLocality }
             OPTIONAL { ?e schema:latitude ?endLat }
             OPTIONAL { ?e schema:longitude ?endLong } }
} ORDER BY ?incident
```

## Authors
| Name | GitHub username |
| :---- | :------------------- |
| Nithin Raju | nithin-06 |
| Peter van der Steeg | PetervdSteeg |
| Juan Simonetti | sjuanandres0 |
| Boles Boktor | |

The first version (2025) was built by DA, Mihir, Nurifeiya, Stephanie and Xiong (GitHub: duyanhtrinh, mihirramani, nurifeiya, yocabano, arashikuma).

## License
[MIT License](https://gh.io/mit)