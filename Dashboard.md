What the queue is doing right now. The tables update by themselves.

You can tick your own boxes here, such as `signed_off`. Leave the runner's properties alone (`status`, `stage`, `waiting`, `blocked_reason`, `attempts`, `branch`, `pr`).

## For You
Ready for your review. Open the item, then tick `signed_off`, `changes_requested` or `dropped`.

> **In the first version (MVP):** `signed_off` and `changes_requested` don't do anything yet. To approve an item, merge its PR on GitHub. To close it without merging, tick `dropped`.

```base
filters:
  and:
    - file.inFolder("For You")
    - file.ext == "md"
    - status != "blocked"
views:
  - type: table
    name: For You
    order:
      - file.name
      - repo
      - priority
      - signed_off
      - changes_requested
      - dropped
      - pr
    sort:
      - property: priority
        direction: ASC
      - property: created
        direction: ASC
```

## Blocked
Hit a problem and needs you.

```base
filters:
  and:
    - file.inFolder("For You")
    - file.ext == "md"
    - status == "blocked"
views:
  - type: table
    name: Blocked
    order:
      - file.name
      - repo
      - blocked_reason
      - stage
      - attempts
      - priority
    sort:
      - property: priority
        direction: ASC
      - property: created
        direction: ASC
```

## Active
Being worked on.

```base
filters:
  and:
    - file.inFolder("Active")
    - file.ext == "md"
views:
  - type: table
    name: Active
    order:
      - file.name
      - repo
      - stage
      - attempts
      - priority
      - paused
    sort:
      - property: priority
        direction: ASC
      - property: created
        direction: ASC
```

## Queued
Waiting for its turn. `waiting` says what it's waiting on, if anything.

```base
filters:
  and:
    - file.inFolder("Queued")
    - file.ext == "md"
views:
  - type: table
    name: Queued
    order:
      - file.name
      - repo
      - priority
      - waiting
      - depends_on
      - paused
    sort:
      - property: priority
        direction: ASC
      - property: created
        direction: ASC
```
