SAM.gov is the official U.S. Government System for contract opportunities, entity information, etc.

## Opportunities
SAM.gov publishes opportunities via a web API.

## Entity Information
SAM.gov publishes a static list of all registered companies here:
- https://sam.gov/data-services/Entity%20Registration/Public%20V2?privacy=Public

The Prospekt server uses this data for the `business_type` attribute for individual companies. To add/update this attribute in the database, run the following command:
```
java -jar prospekt-server.jar -update companies -source sam.gov -input /path/to/file.dat
```
