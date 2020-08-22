I think, everything module related here. So no separate pages for detailed module descriptions. Or maybe not?

# core

# ntd

# log

# memory

# io
This layer is important for data exchange with the file system. It also can handle data encryption with its database class for easy data distribution via the database.

## purpose
- provide loading/storing data to the filesystem
- provide database features with en/decryption
- provide file change monitoring via the database

# format
I though a lot of this layer recently. Here many objects/classes come together.
## Purpose
- Basically its purpose is to take some file format and import/export it into some engine usable representation and also provide a managing feature for imported data that the user can use. Otherwise take engine objects for exporting to some file format.
- Also should it handle import/export data via a resource manager so the user can easily access the data.
## Thoughts
