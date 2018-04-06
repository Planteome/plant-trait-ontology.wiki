Steps when you want to import a term coming from an external ontology:
- update the .txt file of the ontology you want to import a term from
- run the command: `make all_imports`

To update only one ontology:
- run the command: `make imports/{onto}_imports.owl`