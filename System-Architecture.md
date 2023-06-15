LAPIS-SILO:

connections:

- rest api:
-- receives queries -> returns filtered data
-- queries can be found in [cite other wiki entry]

- start instance:
-- mount sequence data + metadata
-- configured through config files
--- provided by the maintainer

- swagger-ui
-- provides endpoints (technical)

LAPIS:
connections:
- rest api
-- receives queries
-- returns filtered data

internal:
- translates queries to silo query and returns message from SILO
- provides authentification
- provides swagger-ui

SILO:
connections:
- rest api
-- receives SILO queries
-- returns filtered data

internal:
- reads data from disk and stores them in the database
- optimizes queries

![Test](https://raw.githubusercontent.com/GenSpectrum/LAPIS/drawio/docs/wiki/test.svg)