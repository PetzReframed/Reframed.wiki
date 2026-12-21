# A numbered import lost its original filename format

The house gives a second copy its own name and Baby Book. Adding a space and number to an eleven or twelve character name used to make a longer name than the original adoption dialog allows. The next download then used a backup filename. The [original game reads the file stem as the name](Babyz-Save-Layout).

The [importer](https://github.com/PetzReframed/Reframed/blob/main/web/babyz/house-import.mjs) reserves room for the number within twelve Windows-1252 bytes when the original name fits. It checks each suggestion against babies and books, including names that differ only by case. A longer name keeps the regular Baby Book limit.

The [storage regression](https://github.com/PetzReframed/Reframed/blob/main/tests/babyz/babyz-storage.test.mjs) generates an adoption whose first two choices are taken, imports a copy, and checks that the saved name and downloaded filename agree.
