# Genomic Toolbox — historical thesis project

This repository is a historical snapshot associated with a thesis project. The available code shows an early web application with researcher and administrator roles, login and registration, and routes for public studies and user listing. The precise research question, individual contribution, thesis link, and approved screenshots need confirmation before this is presented as a completed case study.

## Architecture visible in the snapshot

The server uses Node.js and Express, EJS views, Passport sessions and Mongoose/MongoDB. Routes contain authentication and user-management logic. The checked-in `data/` directory contains MongoDB storage files; their provenance and contents have not been verified and they should not be assumed safe to reuse or publish elsewhere.

## Limitations

This snapshot is incomplete: referenced local modules such as `models/user` and `db`, and several rendered views, are absent. Installing packages alone will not make it run. Dependencies and session configuration are historical and have not been reviewed for current deployment. No end-to-end execution has been verified.
