---
fields:
  - name: kind
    type: Select
    id: rpKind
    path: ""
    options:
      sourceType: ValuesList
      valuesList:
        "1": web
        "2": cli
        "3": library
        "4": database
      valuesListNotePath: ""
      valuesFromDVQuery: ""
version: "2.0"
filesPaths:
  - Repos
fieldsOrder:
  - rpKind
---
Metadata Menu class for repo notes. It applies to every note in `Repos`, so they don't need a `fileClass` property.
