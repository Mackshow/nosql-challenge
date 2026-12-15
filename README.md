# UK Food Hygiene Analysis with MongoDB

This coursework project uses PyMongo and pandas to explore a snapshot of 39,779 UK food establishment records. It shows how to prepare a document collection, query nested inspection scores, run a location search, and summarize results with a MongoDB aggregation pipeline.

## Verified results

| Query | Result |
| --- | --- |
| Hygiene score of 20 | 41 establishments |
| Rating of at least 4 in a local authority whose name contains “London” | 33 establishments |
| Top five establishments rated 5 within 1 km of Penang Flavours | 5 results, ranked by lowest hygiene score, with distance breaking ties |
| Hygiene score of 0, grouped by local authority | 55 authorities; Thanet had the highest count at 1,130 |

These are results from the bundled coursework snapshot, not current inspection ratings. The authority figures are counts, not rates, so they do not compare overall hygiene performance.

## Run locally

Start a **disposable local MongoDB instance** on port 27017. The setup notebook inserts, updates, and deletes documents, so do not point it at a database you use for anything else. Begin with an empty `uk_food` database.

From the repo root, install the Python dependencies and import the bundled dataset using `mongoimport` from MongoDB Database Tools:

```sh
python -m pip install notebook pymongo pandas
mongoimport --db uk_food --collection establishments --file establishments.json --jsonArray
```

1. Run the [setup notebook](NoSQL_setup_starter.ipynb). It prepares the collection, assigns the new restaurant its actual business type ID, and converts coordinates and ratings to numbers.
2. Run the [analysis notebook](NoSQL_analysis_starter.ipynb). It filters and groups the prepared data, and builds a GeoJSON index for the distance query.

For a clean rerun, start with a fresh import so previous notebook changes are not included. The corrected code cells were verified against a fresh MongoDB 7.0.26 import.
