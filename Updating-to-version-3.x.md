## General points to note

Version 3.x requires at least ruby 2.5.

## API changes

There are a number of places where the API has changed between version 2.x and 3.x

### Zip::File

Most changes are due to methods now using named parameters.

#### ::add_buffer

This method has been removed. Please use `::open_buffer` instead.

#### ::count_entries

This is a new method. Use this to count the number of entries in an archive without reading in the whole central directory, or stepping through all the entries with `InputStream`.

### Zip::Entry


### Zip::InputStream


### Zip::OutputStream