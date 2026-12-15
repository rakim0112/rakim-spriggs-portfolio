# CS 499 — Enhancement Three: Databases
**Rakim Spriggs | Southern New Hampshire University**  
**Artifact: CS-340 Grazioso Salvare Animal Shelter Database Layer**

## Artifact description
The Grazioso Salvare animal rescue application uses Python and MongoDB to retrieve and manage Austin Animal Center records for a dashboard that supports identifying potential search-and-rescue dogs. The database access module encapsulates create, read, update, and delete operations.

## Enhancement and rationale
The enhanced database layer introduces configurable connection and authentication settings, a connection timeout, injectable clients, validated mapping inputs, bounded reads, and configurable limits and offsets. Empty write filters and update fields containing operators or dotted paths are rejected. Reads default to a limit of 100 records and permit a maximum of 1,000. These changes make the interface easier to test and reduce the risk of accidental broad modifications. The bounded-read design requires dashboard pagination and stable sorting to preserve predictable access to the complete dataset.

## Testing and evaluation
I reran six offline unit tests using a fake MongoDB client; all six passed. They cover pagination behavior, bounds checking, empty-filter protection, operator-field rejection, and valid write calls. The test runner used a local import shim because PyMongo is not installed in the current test environment. These tests validate application logic against a test double; they do not prove compatibility with a live MongoDB server.

## Skills, outcomes, and reflection
This artifact demonstrates database design trade-offs involving retrieval limits, pagination, input validation, and dependency injection. It also supports a security-minded approach by rejecting empty destructive filters and potentially unsafe update fields. Revisiting the original CRUD module helped me recognize that a working interface is not automatically a safe or scalable database interface. I learned to consider how unbounded reads and broad writes affect reliability and how pagination changes client responsibilities.

## Limitations and next steps
Live MongoDB integration, dashboard compatibility, query latency, index/query-plan behavior, and stable pagination ordering remain unverified. Broad nonempty filters can still match many records; applications must not expose raw query objects to untrusted users. The original dashboard notebook is preserved but has not been integrated with the enhanced module. These limitations are included so the portfolio distinguishes offline unit-test evidence from production database validation.

Original repository: https://github.com/rakim0112/CS340  
Original branch: `main`  
Enhancement branch recorded in milestone narrative: `cs499-enhancement-database-review`