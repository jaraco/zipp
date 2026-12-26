Fixed ``Path.glob('**/...')`` and ``Path.rglob()`` missing entries
at the top level (and directly under a prefix directory),
by making a ``**`` segment match zero or more directories,
consistent with ``pathlib.Path.glob``.
