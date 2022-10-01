The _ZenGin_ uses a lot of custom file formats to store game data like meshes, animations and textures. Originally these
custom formats for specifically made with [Direct3D](https://en.wikipedia.org/wiki/Direct3D#Direct3D_8.0) and later
[DirectX](https://en.wikipedia.org/wiki/DirectX#DirectX_9) in mind and are thus sometimes confusing to understand or
use some proprietary API developed by Microsoft at the time. One example of this is
[DirectMusic](https://en.wikipedia.org/wiki/DirectMusic) which is used for the in-game music.

All of the files used by the _ZenGin_ are binary files with the little-endian byte order or text files encoded with the [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252) character set.

## 1st-party formats

The following is a list of file types and formats used by ZenGin. 

| Format                   |           Extension            | Description                                                                                                                | _phoenix_ Class Name |
|--------------------------|:------------------------------:|----------------------------------------------------------------------------------------------------------------------------|----------------------|
| [[📁 Model Animation\|📁-format-man]] |             `.MAN`             | Contains animations for a model                                                                                            | `animation`          |
| [[📁 Model Hierarchy\|📁-format-mdh]] |             `.MDH`             | Contains skeletal information for a model                                                                                  | `model_hierarchy`    |
| [[📁 Model Mesh\|📁-format-mdm]]      |             `.MDM`             | Contains the mesh of a model                                                                                               | `model_mesh`         |
| [[📁 Model\|📁-format-mdl]]                    |             `.MDL`             | Contains a mesh and a hierarchy which make up a model                                                                      | `model`              |
| [[📁 Morph Mesh Binary\|📁-format-mmb]]        |             `.MMB`             | Contains a morph mesh with its mesh, skeleton and animation data                                                           | `morph_mesh`         |
| [[📁 Multi Resolution Mesh\|📁-format-mrm]]    |             `.MRM`             | Contains a mesh with [CLOD](https://en.wikipedia.org/wiki/Level_of_detail_(computer_graphics)) information                 | `proto_mesh`         |
| [[📁 Mesh\|📁-format-msh]]                     |             `.MSH`             | Contains mesh vertices and vertex features like materials                                                                  | `mesh`               |
| [[📁 Daedalus Script Binaries\|📁-format-script]] |             `.DAT`             | Contains a compiled _Daedalus_ script                                                                                      | `script`             |
| [[📁 Texture\|📁-format-tex]]                  |             `.TEX`             | Contains texture data in a variety of formats                                                                              | `texture`            |
| [[📁 Font\|📁-Font-File-(.FNT)]]                     |             `.FNT`             | Contains font data                                                                                                         | `font`               |
| [[📁 ZenGin Archive\|📁-ZenGin-Archive-File-(.ZEN)]]           |             `.ZEN`             | Contains various structured data. Used mostly for world hierarchy data and object persistence.                             | `archive`            |
| [[📁 Text/Cutscenes\|📁-format-csl]]           | `.BIN`, `.CSL`, `.DAT`, `.LSC` | Contains text and cutscene data                                                                                            | `messages`           |
| [[📁 Model Script\|📁-format-mds]]             |             `.MDS`             | Contains model animation script data and associated hierarchy and mesh information                                         | `model_script`       |
| [[📁 Model Script Binary\|📁-format-msb]]      |             `.MSB`             | Contains model animation script data and associated hierarchy and mesh information (binary form)                           | `model_script`       |
| [[📁 Virtual Disk\|📁-Virtual-Disk-File-(.VDF)]]             |             `.VDF`             | Contains a directory structure containing multiple files; similar to [tar](https://en.wikipedia.org/wiki/Tar_(computing)). | `vdf_file`           |


## 3rd-party formats

The _ZenGin_ uses the following 3rd-party file formats:

* [DirectMusic](https://en.wikipedia.org/wiki/DirectMusic) for the soundtrack
* [DXT1](https://en.wikipedia.org/wiki/S3_Texture_Compression#DXT1)
  , [DXT3](https://en.wikipedia.org/wiki/S3_Texture_Compression#DXT2_and_DXT3)
  and [DXT5](https://en.wikipedia.org/wiki/S3_Texture_Compression#DXT4_and_DXT5) for texture compression
* [WAV](https://en.wikipedia.org/wiki/WAV) for speech and sound effects
* [TGA](https://en.wikipedia.org/wiki/Truevision_TGA) for uncompressed images
* [Bink](http://www.radgametools.com/bnkmain.htm) for cutscene videos

For all of these, Open Source parsers are available, however some of them are no longer maintained. For _DirectMusic_
there is [libdmusic](https://github.com/libdmusic/libdmusic), for _DXT_ decompression there is 
[squish](https://sourceforge.net/projects/libsquish/), [stb](https://github.com/nothings/stb) can also decompress
_DXT_-compressed files and can read in _TGA_ files and [ffmpeg](https://github.com/FFmpeg/FFmpeg) can load Bink video.