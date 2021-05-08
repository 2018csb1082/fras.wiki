# REFACTORING for FRAS
# Welcome to refracting.md, which shows all the code refactored by me:

## In api_service/common.py
### db_connect
* Added a try-except in db_connect to let the server know if we cannot connect to the database. This would help with debugging any problem related to the database.