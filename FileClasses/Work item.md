---
fields:
  - name: repo
    type: Select
    id: wiRepo
    path: ""
    options:
      sourceType: ValuesFromDVQuery
      valuesList: {}
      valuesListNotePath: ""
      valuesFromDVQuery: 'dv.pages(''"Repos"'').map(p => "[[" + p.file.name + "]]").array().sort()'
  - name: priority
    type: Select
    id: wiPrio
    path: ""
    options:
      sourceType: ValuesList
      valuesList:
        "1": 1 Urgent
        "2": 2 High
        "3": 3 Normal
        "4": 4 Low
      valuesListNotePath: ""
      valuesFromDVQuery: ""
  - name: depends_on
    type: Multi
    id: wiDeps
    path: ""
    options:
      sourceType: ValuesFromDVQuery
      valuesList: {}
      valuesListNotePath: ""
      valuesFromDVQuery: 'dv.pages(''"Filed" or "Queued" or "Active" or "For You" or "Completed"'').where(p => p.file.path !== current?.file?.path).map(p => "[[" + p.file.name + "]]").array().sort()'
  - name: status
    type: Select
    id: wiStat
    path: ""
    options:
      sourceType: ValuesList
      valuesList:
        "1": filed
        "2": queued
        "3": active
        "4": for_you
        "5": blocked
        "6": merged
        "7": dropped
      valuesListNotePath: ""
      valuesFromDVQuery: ""
  - name: stage
    type: Select
    id: wiStag
    path: ""
    options:
      sourceType: ValuesList
      valuesList:
        "1": design
        "2": design_review
        "3": build
        "4": gate
        "5": code_review
        "6": fix
        "7": break_it
        "8": packet
        "9": signoff
        "10": revise
        "11": merge
      valuesListNotePath: ""
      valuesFromDVQuery: ""
version: "2.0"
filesPaths:
  - Filed
  - Queued
  - Active
  - For You
  - Completed
fieldsOrder:
  - wiRepo
  - wiPrio
  - wiDeps
  - wiStat
  - wiStag
---
Metadata Menu class for work items. It applies to every note in the folders listed under `filesPaths`, including subfolders, so items don't need a `fileClass` property.

The runner owns `status` and `stage`. Their dropdowns are only for fixing something by hand.

The allowed values come from "Property reference" in the design doc. If they change there, change them here too.
