`ref.dat` is just a standard ZIP file which contains the bulk of the assets used in Blish HUD and is included in the same directory that _Blish HUD.exe_ is in.  These assets include textures, sounds effects, data files, and even modules themselves.  We use special `IDataReader`s (unrelated to the one in `System.Data`) to read the contents of `ref.dat` at runtime.  Specifically for `ref.dat` we use `ZipArchiveReader` and the `ContentService` to read files.

### Loading textures and audio from `ref.dat` with the `ContentService`

### Reading files from `ref.dat` with `ZipArchiveReader`