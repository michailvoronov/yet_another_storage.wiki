# Yet Another Storage

## Basic definitions
**Physical volume (PV)** - a single physical storage unit that could be accessed by special device class.

**Catalog** - any prefix substring from prefix trie built on all PV keys of PV. F.e. assume that we have 3 keys: "/home/user1/file1", "/home/user1/file2", "/home/user2/file". Since if we have chosen "/home/us" (or any other prefix substring of "/home/user") catalog that we have an access to all of these keys.

## PV layout

Each PV has the following layout:

### PVHeader
  The PVHeader contains information about version, cluster size, bin counts, priority, and offsets of all other structures.

### Freelists
  Freelists exploits the same concept as fastbin in (dl)ptmalloc. In the current version cluster size could be choosen arbitrarily but by default equals 3840 bytes (to guarantee fit page size on x86/amd64). Because of this there are following freelist buckets | 12 | 16 | <64 | <100 | <128 | <256 | <512 | <1024 | <1520 | <2048 | <3840 | have been chosen.
 
### Inverted index
  The main purpose of inverted index in PV is keeping information (mainly offsets) for all keys. In the current version inverted index is based on Aho-Corasick algorithm. In PV it is saved in serialized view.

### Data
  Similar to common filesystems: PV divided to clusters with choosen size and has several types of data entry. For the current version there are 3 types:
  1. "simple" 4 bytes type,
  2. "simple" 8 bytes type,
  3. "complex" type with non-fixed size.

  The first two have a simple header with minimum size (12 bytes and 16 bytes respectively). It is assummed that these types of headers can't occupy several clusters. 
  The third type can occupy several clusters and so has a special structure with link to next chunk (single linked list). Each headers could be in 2 states: allocated and freed. In the first state it simply contains user's data but in the second state instead of data it has a link to the next freed chunk of corresponded size (see section about Freelists). The begining of this list always located at freelist bins.

## Storage
Storage is a some kind of virtual PV. It is also based on the same inverted index as PV. Storage support mounting of any catalog of PV to any virtual Storage catalog. Also it is possible to mount any several catalogs of one PV to several catalogs of Storage. In case of path ambiguity operations are performed according to PV priority (user specifies priority on PV creating).
 
## General idea
Since it's assumed that a PV could have a too big size to keep it all in RAM each PV is represented in memory only by inverted index and freelists bins. To minimize memory overhead the inverted index contains only offset of data entry in PV. All other information (type and expired date) about keys is located in the entry header. So all common operations on PV suggest prefix index traversal to find a offset of value PV, then determine entry types (simple4, simple8 or complex) and expired status and then execution of the operation itself. Freelist bins are used to write new entry to PV. In the current version of library all freed entries are located in several single linked lists and freelist helper provides capability to give a most sutable chunk. If there aren't any freed chunk of corresponded size in the freelist PV is physically expanded to several cluster size. So in general case there's no need to long traversal through PV structre with a lot of i/o operation.

Library is based on templates and in current version supports unicode, 32/64 bit operation mode (in 32 bit size of PV is limited by 2**32 bytes but it implies less overhead) and generic device class (that should implement only few operations - open/read/write/close).

At the moment YAS supports the following types:
- int8_t
- uint8_t
- int16_t
- uint16_t
- int32_t
- uint32_t
- float (assumed 4 bytes at size)
- int64_t
- uint64_t
- double
- std::string
- std::vector<uint8_t>