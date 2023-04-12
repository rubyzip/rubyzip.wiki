## General points to note

⚠️ **Please read this list in full as all of these points affects the operation, or behaviour, of the whole library in some way.** ⚠️

* Version 3.x requires **at least ruby 2.5**.
* Zip64 extensions support is **turned on by default**. This should not affect reading files at all, but if you really need to ensure that Zip64 extensions are not used (say, because you need to support a really old version of ZIP) then you can turn them off. See the Configuration section of the README for details of this.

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

#### ::open_buffer

Don't assume that opening a buffer is to create a new archive in it. Also now uses named parameters for readability:

```diff
-      def open_buffer(io, **options)
+      def open_buffer(io = ::StringIO.new, create: false, **options)
```

#### ::split

No changes in functionality, but now uses named parameters for readability:

```diff
-    def split(zip_file_name, segment_size = MAX_SEGMENT_SIZE, delete_zip_file = true, partial_zip_file_name = nil)
+    def split(zip_file_name, segment_size: MAX_SEGMENT_SIZE, delete_original: true, partial_zip_file_name: nil)
```

#### #get_output_stream

No changes in functionality, but now uses named parameters for readability:

```diff
-    def get_output_stream(entry, permission_int = nil, comment = nil,
-                          extra = nil, compressed_size = nil, crc = nil,
-                          compression_method = nil, compression_level = nil,
-                          size = nil, time = nil, &a_proc)
+    def get_output_stream(entry, permissions: nil, comment: nil,
+                          extra: nil, compressed_size: nil, crc: nil,
+                          compression_method: nil, compression_level: nil,
+                          size: nil, time: nil, &a_proc)
```

### Zip::Entry

#### ::new

No changes in functionality, but now uses named parameters for readability:

```diff
-    def initialize(*args)
+    def initialize(
+      zipfile = '', name = '',
+      comment: '', size: 0, compressed_size: 0, crc: 0,
+      compression_method: DEFLATED,
+      compression_level: ::Zip.default_compression,
+      time: ::Zip::DOSTime.now, extra: ::Zip::ExtraField.new
+    )
```

#### #mtime=

New method. A new alias of `#time=`

#### #zip64?

New method. A cleaner way to detect an `Entry` that has ZIP64 extensions present.

### Zip::InputStream

#### #read

This method now returns the empty string `''` if it is passed zero for `number_of_bytes`.

#### #size

New method. This returns the uncompressed size of the current entry in bytes, or `nil` if there is no current entry.

### Zip::OutputStream

#### ::new

No changes in functionality, but now uses named parameters for readability:

```diff
-    def initialize(file_name, stream = false, encrypter = nil)
+    def initialize(file_name, stream: false, encrypter: nil)
```

#### ::open

No changes in functionality, but now uses named parameters for readability:

```diff
-      def open(file_name, encrypter = nil)
+      def open(file_name, encrypter: nil)
```

#### ::write_buffer

No changes in functionality, but now uses named parameters for readability:

```diff
-      def write_buffer(io = ::StringIO.new(''), encrypter = nil)
+      def write_buffer(io = ::StringIO.new(''), encrypter: nil)
```