NAME

    MakeLibrary - construct a library

SYNOPSIS

    library = MakeLibrary(vectors, structure, init, dSize, segList);
    struct Library *MakeLibrary(APTR vectors, APTR structure,
    UINT32(*init)(struct Library*, APTR, struct SysBase*),
    UINT32 dataSize, UINT32* segList);

FUNCTION

    This function is used for constructing a library vector and data
    area.  The same call is used to make devices.  Space for the library
    is allocated from the system's free memory pool.  The data portion of
    the library is initialized.  init may point to a library specific
    entry point.

INPUTS

    vectors - pointer to an array of function pointers or function
            displacements.  The array contains absolute
            function pointers. The vector list is terminated by a -1
            (of the same size as the pointers).

    structure - points to a data region.  If NULL,
            then it will not be used.

    init -  If non-NULL, an entry point that will be called before adding
            the library to the system.
            The result of the init function must be the library address,
            or NULL for failure.

    dSize - the size of the library data area, including the
            standard library node data.  This must be at least
            sizeof(struct Library).

    segList - pointer to an SegList (segment list).
             This is passed to a library's init code, and is used later
             for removing the library from memory.

RESULT

    library - the reference address of the library.  This is the
              address used in references to the library, not the
              beginning of the memory area allocated.  If the library
              vector table require more system memory than is
              available, this function will return NULL.

SEE ALSO

	[[DisposeLibrary]]
