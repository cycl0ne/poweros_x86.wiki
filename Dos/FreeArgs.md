NAME

	FreeArgs - Free allocated memory after ReadArgs().

SYNOPSIS

	FreeArgs(rdargs);
	void FreeArgs(struct RDArgs *);

FUNCTION

	Frees memory allocated to return arguments in from ReadArgs(). If
	ReadArgs allocated the RDArgs structure it will be freed. If NULL
	is passed in this function does nothing.

INPUTS

	rdargs - structure returned from ReadArgs() or NULL.

SEE ALSO

	* [ReadArgs](https://github.com/cycl0ne/poweros_x86/wiki/ReadArgs)
