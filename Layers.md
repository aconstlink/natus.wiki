I think, everything module related here. So no separate pages for detailed module descriptions. Or maybe not?

# core
## purpose
- provide most important macros
- provide most basic utility functions

# ntd
Wraps std. This is mainly used for memory allocator concerns.
## purpose
- provide std wrapped classes to the engine
- works inplace with std classes
- natus memory managed std objects via memory

# log
The logging layer is spread throughout the engine to provide logging features. It is easily extendable through logger that can be attached to the logging system.
## purpose
- provide a logging mechanism
- multiple message types like status, warning, error, ...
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
