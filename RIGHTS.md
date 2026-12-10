# License scope

## Apache-2.0 evaluator files

Copyright 2026 Christopher Campbell. The following files are licensed under
Apache-2.0, reproduced in LICENSE-EVALUATOR:

- `challenge.schema.json`
- `src/nexus_blackbox_gateway/rig.py`
- `src/nexus_blackbox_gateway/suite.py`
- `examples/basic-blackbox-challenge.json`

The two client scripts can be copied and run standalone without importing the
server package. For example:

```bash
python src/nexus_blackbox_gateway/rig.py --help
python src/nexus_blackbox_gateway/suite.py --help
```

Retain this scope record and LICENSE-EVALUATOR when redistributing these files.
The clients require their declared third-party libraries, which retain their own
licenses. This grant permits commercial reuse of the listed evaluator files.

## Reserved server and other material

The root LICENSE reserves otherwise-unlicensed locally owned server, adapter and
other material. Package __init__.py imports the server app and is not included in
the evaluator grant. Use the standalone scripts for evaluator-only reuse.

Hosted service access, private target integration and deployment permissions are
separate from copyright permissions in the evaluator files. No private Nexus,
third-party ownership or service-access rights are granted by this record.
