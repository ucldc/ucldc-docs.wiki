## is there an ARK?

**yes**

If the metadata has [anything that looks like an ARK](http://pythex.org/?regex=(ark%3A%2F%5Cd%5Cd%5Cd%5Cd%5Cd%5C%2F%5B%5E%2F%7C%5Cs%5D*)&test_string=11747--http%3A%2F%2Fark.cdlib.org%2Fark%3A%2F13030%2Fkt0m3nb6sv%0Aark%3A%2F13030%2Fkt0m3nb6sv%0A92--003506a9-9973-4226-8b9f-3cae346be507%0A154--edu.ucla.library.specialCollections.losAngelesDailyNews%3A5085%0A113--http%3A%2F%2Fwww.library.ucsb.edu%2FOBJID%2FCylinder9038%2F%0A8540--bb76120887%2F&ignorecase=0&multiline=0&dotall=1&verbose=1) in `identifier` metadata, use the ARK as the `pretty_id`; starting with `ark:/` and ending with a non-whitespace character.

**no**

next question

## is it from UCSD?

**yes**

Clean it up to look like an ARK 

`ark:/20775/` + local id

**no**

## is it from Nuxeo?

**yes**

use the uuid

** no **

md5 checksum of couchdb id