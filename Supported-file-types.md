# Supported / Detected Formats

**Legend:**  
• Some extensions map to **multiple MIME types** (listed with “/” or bullets).  
• Items marked *(ZIP-based)* are detected via ZIP container inspection (e.g., `[Content_Types].xml`, `mimetype`, or entries).  
• Categories align with your detectors: `archive`, `document`, `binary` (executables), `font`, `image`, `media`, `misc`, `text` (XML family), and a dedicated `zip-based` section.

## Archive Types

| Extension | MIME Type | Description |
|---|---|---|
| 7z | application/x-7z-compressed | 7-Zip compressed archive |
| ace | application/x-ace-compressed | ACE archive |
| ar | application/x-unix-archive | Unix archive (ar) |
| arj | application/x-arj | ARJ archive |
| bz2 | application/x-bzip2 | bzip2 compressed data |
| cab | application/vnd.ms-cab-compressed | Microsoft Cabinet |
| cpio | application/x-cpio | CPIO archive |
| deb | application/x-deb | Debian package |
| dmg | application/x-apple-diskimage | Apple disk image |
| gz | application/gzip | gzip compressed data |
| lz | application/x-lzip | Lzip compressed data |
| lz4 | application/x-lz4 | LZ4 frame |
| lzh | application/x-lzh-compressed | LHA/LZH archive |
| rpm | application/x-rpm | RPM package |
| tar | application/x-tar | tar archive |
| xz | application/x-xz | XZ compressed data |
| z | application/x-compress | compress(1) (Z) |
| zst | application/zstd | Zstandard compressed data |
| zip | application/zip | ZIP archive *(container; see ZIP-based)* |

## ZIP-based Formats (OOXML, ODF, EPUB, APK, JAR, XPI, 3MF, Visio)

| Extension | MIME Type | Description |
|---|---|---|
| epub | application/epub+zip | EPUB eBook *(ZIP-based)* |
| odt | application/vnd.oasis.opendocument.text | ODT *(ZIP-based)* |
| ott | application/vnd.oasis.opendocument.text-template | ODT template *(ZIP-based)* |
| ods | application/vnd.oasis.opendocument.spreadsheet | ODS *(ZIP-based)* |
| ots | application/vnd.oasis.opendocument.spreadsheet-template | ODS template *(ZIP-based)* |
| odp | application/vnd.oasis.opendocument.presentation | ODP *(ZIP-based)* |
| otp | application/vnd.oasis.opendocument.presentation-template | ODP template *(ZIP-based)* |
| odg | application/vnd.oasis.opendocument.graphics | ODG *(ZIP-based)* |
| otg | application/vnd.oasis.opendocument.graphics-template | ODG template *(ZIP-based)* |
| docx | application/vnd.openxmlformats-officedocument.wordprocessingml.document | Word (OOXML) *(ZIP-based)* |
| docm | application/vnd.ms-word.document.macroenabled.12 | Word macro-enabled *(ZIP-based)* |
| dotx | application/vnd.openxmlformats-officedocument.wordprocessingml.template | Word template *(ZIP-based)* |
| dotm | application/vnd.ms-word.template.macroenabled.12 | Word macro template *(ZIP-based)* |
| pptx | application/vnd.openxmlformats-officedocument.presentationml.presentation | PowerPoint (OOXML) *(ZIP-based)* |
| pptm | application/vnd.ms-powerpoint.presentation.macroenabled.12 | PPT macro-enabled *(ZIP-based)* |
| potx | application/vnd.openxmlformats-officedocument.presentationml.template | PPT template *(ZIP-based)* |
| potm | application/vnd.ms-powerpoint.template.macroenabled.12 | PPT macro template *(ZIP-based)* |
| ppsx | application/vnd.openxmlformats-officedocument.presentationml.slideshow | PowerPoint slideshow *(ZIP-based)* |
| ppsm | application/vnd.ms-powerpoint.slideshow.macroenabled.12 | PPT slideshow macro *(ZIP-based)* |
| xlsx | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet | Excel (OOXML) *(ZIP-based)* |
| xlsm | application/vnd.ms-excel.sheet.macroenabled.12 | Excel macro-enabled *(ZIP-based)* |
| xltx | application/vnd.openxmlformats-officedocument.spreadsheetml.template | Excel template *(ZIP-based)* |
| xltm | application/vnd.ms-excel.template.macroenabled.12 | Excel macro template *(ZIP-based)* |
| 3mf | model/3mf | 3D Manufacturing Format *(ZIP-based)* |
| vsdx | application/vnd.visio | Visio Drawing *(ZIP-based)* |
| vstx | application/vnd.ms-visio.template.main+xml | Visio Template *(ZIP-based)* |
| apk | application/vnd.android.package-archive | Android package *(ZIP-based)* |
| jar | application/java-archive | Java archive *(ZIP-based)* |
| xpi | application/x-xpinstall | Mozilla add-on *(ZIP-based)* |

## Document Types

| Extension | MIME Type | Description |
|---|---|---|
| pdf | application/pdf | Portable Document Format |
| rtf | application/rtf | Rich Text Format |
| mobi | application/x-mobipocket-ebook | Mobipocket eBook |
| eps | application/eps | Encapsulated PostScript |
| ps | application/postscript | PostScript |
| chm | application/vnd.ms-htmlhelp | Microsoft Compiled HTML Help |
| msi | application/x-msi | Windows Installer Database |
| xls | application/vnd.ms-excel | Excel (binary) |
| vsd | application/vnd.visio | Visio (binary) |
| indd | application/x-indesign | Adobe InDesign |
| pst | application/vnd.ms-outlook | Outlook Personal Storage |
| rdf | application/rdf+xml | RDF XML |
| rtf | application/rtf | Rich Text Format |

## Executables / Binaries

| Extension | MIME Type | Description |
|---|---|---|
| exe | application/x-msdownload | Windows PE executable |
| elf | application/x-elf | Executable and Linkable Format |
| macho | application/x-mach-binary | macOS Mach-O executable |
| class | application/java-vm | Java bytecode |
| swf | application/x-shockwave-flash | Adobe Flash |
| wasm | application/wasm | WebAssembly binary |
| luac | application/x-lua-bytecode | Lua bytecode |
| nes | application/x-nintendo-nes-rom | NES ROM |
| crx | application/x-google-chrome-extension | Chrome extension package |

## Font Files (and Cursor/Icon via same detector)

| Extension | MIME Type | Description |
|---|---|---|
| ttf | font/ttf | TrueType font |
| otf | font/otf | OpenType font |
| ttc | font/collection | TrueType Collection |
| woff | font/woff | WOFF |
| woff2 | font/woff2 | WOFF2 |
| eot | application/vnd.ms-fontobject | Embedded OpenType |
| ico | image/x-icon | Windows icon |
| cur | image/x-icon | Windows cursor |

## Image Types

| Extension | MIME Type | Description |
|---|---|---|
| jpg | image/jpeg | JPEG |
| png | image/png | Portable Network Graphic |
| gif | image/gif | GIF |
| webp | image/webp | WebP |
| bmp | image/bmp | Bitmap |
| psd | image/vnd.adobe.photoshop | Photoshop document |
| jxr | image/vnd.ms-photo | JPEG XR |
| jxl | image/jxl | JPEG XL |
| avif | image/avif | AVIF |
| heic | image/heic • image/heic-sequence • image/heif • image/heif-sequence | HEIF/HEIC family |
| icns | image/icns | macOS icon |
| bpg | image/bpg | Better Portable Graphics |
| jp2 | image/jp2 | JPEG 2000 image |
| jpx | image/jpx | JPEG 2000 (JPX) |
| jpm | image/jpm | JPEG 2000 (JPM) |
| mj2 | image/mj2 | Motion JPEG 2000 |
| tif | image/tiff | TIFF |
| cr2 | image/x-canon-cr2 | Canon RAW (CR2) |
| cr3 | image/x-canon-cr3 | Canon RAW (CR3) |
| j2c | image/j2c | JPEG-2000 codestream |
| ktx | image/ktx | Khronos Texture |
| dcm | application/dicom | DICOM medical image |
| orf | image/x-olympus-orf | Olympus RAW |
| raf | image/x-fujifilm-raf | Fujifilm RAW |
| rw2 | image/x-panasonic-rw2 | Panasonic RAW |
| xcf | image/x-xcf | GIMP image |

## Media Types (Audio / Video)

| Extension | MIME Type | Description |
|---|---|---|
| 3gp | video/3gpp | 3GPP video |
| 3g2 | video/3gpp2 | 3GPP2 video |
| ac3 | audio/vnd.dolby.dd-raw | AC-3 |
| aif | audio/aiff | AIFF |
| amr | audio/amr | AMR narrowband |
| ape | audio/ape | Monkey’s Audio |
| au | audio/basic | Sun/NeXT AU |
| avi | video/vnd.avi | AVI |
| dsf | audio/x-dsf | DSD stream (Sony) |
| flac | audio/x-flac | FLAC |
| flv | video/x-flv | Flash video |
| it | audio/x-it | Impulse Tracker |
| m4a | audio/mp4 | MPEG-4 Audio (M4A) |
| m4v | video/x-m4v | MPEG-4 Video (Apple) |
| mid | audio/midi | MIDI |
| mkv | video/x-matroska | Matroska |
| webm | video/webm | WebM (Matroska subset) |
| mov | video/quicktime | QuickTime |
| mp2 | audio/mpeg | MPEG-1/2 Layer II |
| mp3 | audio/mpeg | MP3 |
| mp4 | video/mp4 • audio/mpeg | MPEG-4 container |
| mpc | audio/x-musepack | Musepack |
| mpg | video/mpeg | MPEG Program Stream/Video |
| mts | video/mp2t | MPEG-TS (AVCHD) |
| mxf | application/mxf | Material eXchange Format |
| oga | audio/ogg | Ogg Vorbis (audio) |
| ogg | audio/ogg | Ogg Vorbis (audio) |
| ogm | video/ogg | Ogg media |
| ogv | video/ogg | Ogg video |
| ogx | application/ogg | Ogg container (generic) |
| opus | audio/opus | Opus in Ogg |
| qcp | audio/qcelp | QCELP |
| rm | application/vnd.rn-realmedia | RealMedia |
| wav | audio/vnd.wave | WAV (RIFF) |
| wmv | video/x-ms-wmv | Windows Media Video |
| voc | audio/x-voc | Creative Voice |
| s3m | audio/x-s3m | Scream Tracker 3 |
| xm | audio/x-xm | FastTracker XM |

## Web / Markup / XML Family

| Extension | MIME Type | Description |
|---|---|---|
| html | text/html | HTML document |
| svg | image/svg+xml | Scalable Vector Graphics |
| xml | application/xml | XML (generic) |
| rdf | application/rdf+xml | RDF/XML |
| rss | application/rss+xml | RSS 2.0 feed |

## Data, 3D, CAD & DB

| Extension | MIME Type | Description |
|---|---|---|
| sqlite | application/x-sqlite3 | SQLite DB |
| parquet | application/vnd.apache.parquet | Apache Parquet |
| pcap | application/vnd.tcpdump.pcap | Packet Capture |
| icc | application/vnd.iccprofile | ICC color profile |
| glb | model/gltf-binary | glTF 2.0 binary |
| fbx | application/x.autodesk.fbx | Autodesk FBX (binary) |
| arrow | application/vnd.apache.arrow.file | Apache Arrow file |
| avro | application/avro | Apache Avro |
| drc | application/vnd.google.draco | Draco 3D mesh |
| dwg | image/vnd.dwg | AutoCAD DWG (R13+) |
| shp | application/x-esri-shape | ESRI Shapefile (main) |
| stl | model/stl | Stereolithography |
| blend | application/x-blender | Blender scene |
| g3drem | application/octet-stream | Silhouette/Gerber (vendor-specific marker) |
| studio3 | application/octet-stream | Silhouette Studio v3 |

## System & Miscellaneous

| Extension | MIME Type | Description |
|---|---|---|
| ani | application/x-navi-animation | Animated cursor (RIFF) |
| alias | application/x.apple.alias | macOS alias |
| dat | application/x-ft-windows-registry-hive | Windows registry hive |
| lnk | application/x.ms.shortcut | Windows shortcut |
| pgp | application/pgp-encrypted | PGP message |
| reg | application/x-ms-regedit | Windows .reg |
| ics | text/calendar | iCalendar |
| vcf | text/vcard | vCard |
| vtt | text/vtt | WebVTT captions |
| rm | application/vnd.rn-realmedia | RealMedia container |
| unicorn | application/unicorn | Custom/proprietary marker |

---

### Notes & Edge Cases

- **HEIC/HEIF family:** Detected via `ftyp` brands (`heic`, `heix`, `hevc`, `hevx`, `mif1`, `msf1`) and sequence variants. Table lists the full set your detector emits: `image/heic`, `image/heic-sequence`, `image/heif`, `image/heif-sequence`.
- **MP4 vs AAC-in-MP4:** The detector may yield `video/mp4` for ISO BMFF brands and `audio/mpeg` when parsing certain AAC frame signatures in MP4. Both are listed under **mp4** to reflect actual outcomes.
- **Matroska vs WebM:** Both share EBML; detector checks the DocType to distinguish `mkv` vs `webm`.
- **ZIP-based disambiguation:** Where `ZipArchive` is available, detection prefers internal `mimetype`/`[Content_Types].xml`; otherwise it falls back to buffer scanning.
