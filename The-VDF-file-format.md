The _VDF_ file format is a file container format like [tar](https://en.wikipedia.org/wiki/Tar_(computing)) or
[ZIP](https://en.wikipedia.org/wiki/ZIP_(file_format)) without compression. It can store up to 4GB of data split up
between multiple files and ordered into folders. _phoenix_ implements a parser and utility program for VDF files.

VDF files are consist of three parts: a header, the file catalog and the file data section. The header contains
general information about the file while the catalog describes the layout of the virtual files within the container
including directory information.

## Header

The header is always 296 bytes in size and starts at byte 0 of the VDF file. It is layed out as follows:

| Field          | Type       | Count | Description                                                                         |
|----------------|------------|-------|-------------------------------------------------------------------------------------|
| Comment        | `char`     | 256   | An ISO-8859-1 encoded string describing the content of the container.               |
| Signature      | `char`     | 16    | A magic value<sup>[1](#f1)</sup> determining the game version the file was made for. |
| Entry Count    | `uint32_t` | 1     | The total number of entries (meaning directories and files) in the container.        |
| File Count     | `uint32_t` | 1     | The total number of files in the container.                                          |
| Timestamp      | `uint32_t` | 1     | A [DOS timestamp](#dos-timestamp) describing the file creation date.                 |
| Size           | `uint32_t` | 1     | The total size of the file in bytes.                                                 |
| Catalog Offset  | `uint32_t` | 1     | The offset of the [catalog](#catalog) from the beginning of the file in bytes.        |
| Version        | `uint32_t` | 1     | The version of the file format used. Always `0x50`.                                  |

## Catalog

The catalog describes the directory and file structure contained within the VDF file. Each entry is either a file or a
directory entry. File entries always point to an address in the data section of the container while directory entries
always point to a subsection of the catalog listing the child entries of the directory. Here's a basic example:

```
00 _WORK/  -> 01
01   DATA/    -> 03
02   CUSTOM/  -> 10
03     ANIMS/     -> 05
04     TEXTURES/  -> 07
05       ANIM1.MAN
06       ANIM2.MAN
07       TEXTURE_A.TEX
08       TEXTURE_B.TEX
09       TEXTURE_C.TEX
10     MYFILE.WAV
```

As you can see, the full path of `ANIM1.MAN` would be `_WORK/DATA/ANIMS/ANIM1.MAN`. Notice that all entries of a
directory are always listed right after each other, and their respective child entries are listed after the parent
folder's entries.

The actual data is structured like this:

| Field          | Type       | Count | Description                                                                                                                                                                                               |
|----------------|------------|-------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name           | `char`     | 64    | An ISO-8859-1 encoded string containing the name of the entry.                                                                                                                                            |
| Offset         | `uint32_t` | 1     | If the entry is a file, this contains the offset of the file's data from the beginning of the VDF file. If it is a directory, this contains the index of the first child entry in the catalog.            |
| Size           | `uint32_t` | 1     | The size of the file if the entry is a file, otherwise contains `0`.                                                                                                                                      |
| Type           | `uint32_t` | 1     | A bitmask describing the type of the entry. If bit `0x80000000` is set, the entry is a directory, otherwise it is a file. If bit `0x40000000` is set, the entry is the last in the parent directory<sup>[2](#f2)</sup>. |
| Attributes     | `uint32_t` | 1     | Extra attributes for the entry. Unused.                                                                                                                                                                   |

## DOS timestamp

The timestamp format used for VDF files has been called a "DOS timestamp", however I can not find any reference to this format online. In any case, these timestamps are saved in a 32-bit unsigned integer and formatted like this:

```
             year           day         minute
             ---------      -----       ------
0x2D65bbb3 = 0b0010110'1011'00101'10111'011101'10011
                       ----       -----        -----
                      month        hour       second

```

There are some quirks with this format too:
* `year` denotes the number of years after 1980, so here the actual year would be `1980 + 0b0010110 = 2002`
* `month` starts at `1 = January`
* `second` stores only down to 2-second precision, so here the actual seconds value would be `0b10011 * 2 = 38`.

Here's a reference implementation as used by _phoenix_:

```cpp 	
std::time_t dos_to_unix_time(std::uint32_t dos) noexcept {
	struct tm t {};

	t.tm_year = ((int) ((dos >> 25) & 0x7F)) + 80;
	t.tm_mon = ((int) ((dos >> 21) & 0xF)) - 1;
	t.tm_mday = (int) ((dos >> 16) & 0x1F);
	t.tm_hour = (int) ((dos >> 11) & 0x1F);
	t.tm_min = (int) ((dos >> 5) & 0x3F);
	t.tm_sec = ((int) ((dos >> 0) & 0x1F)) * 2;

	return timegm(&t);
}

std::uint32_t unix_time_to_dos(std::time_t nix) noexcept {
	struct std::tm* t {std::gmtime(&nix)};
	std::uint32_t dos {0};

	dos |= (t->tm_year - 80) << 25;
	dos |= (t->tm_mon + 1) << 21;
	dos |= t->tm_mday << 16;
	dos |= t->tm_hour << 11;
	dos |= t->tm_min << 5;
	dos |= (t->tm_sec / 2) << 0;

	return dos;
}
```

***

<a name="f1"><sup>1</sup></a> The signature is always `PSVDSC_V2.00\r\n\r\n` for VDF files published with Gothic and `PSVDSC_V2.00\n\r\n\r` for
files used for Gothic II

<a name="f2"><sup>2</sup></a> Referring back to the example, the `0x40000000` (or 'last') bit will be set for entries `_WORK/`, `CUSTOM/`
, `TEXTURES/`, `ANIM2.MAN`, `TEXTURE_C.TEX` and `MYFILE.WAV`.
