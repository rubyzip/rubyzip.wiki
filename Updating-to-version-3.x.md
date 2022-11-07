## General points to note

Version 3.x requires at least ruby 2.5.

## API changes

There are a number of places where the API has changed between version 2.x and 3.x

### Zip::File

Most changes are due to methods now using named parameters.

#### ::new

No changes in functionality, but now uses named parameters for readability:

```diff
-    def initialize(path_or_io, create = false, buffer = false, options = {})
+    def initialize(path_or_io, create: false, buffer: false, **options)
```

In general, use of `File::new` is discouraged; favour `::open` and `::open_buffer` if possible.

#### ::add_buffer

This method has been removed. Please use `::open_buffer` instead.

#### ::count_entries

This is a new method. Use this to count the number of entries in an archive without reading in the whole central directory, or stepping through all the entries with `InputStream`.

#### ::open

No changes in functionality, but now uses named parameters for readability:

```diff
-      def open(file_name, create = false, options = {})
+      def open(file_name, create: false, **options)
```

#### ::split

No changes in functionality, but now uses named parameters for readability:

```diff
-    def split(zip_file_name, segment_size = MAX_SEGMENT_SIZE, delete_zip_file = true, partial_zip_file_name = nil)
+    def split(zip_file_name, segment_size: MAX_SEGMENT_SIZE, delete_original: true, partial_zip_file_name: nil)
```

### Zip::Entry


### Zip::InputStream


### Zip::OutputStream