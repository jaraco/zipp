``Path.exists()`` now returns ``True`` for the archive root, and
``Path.is_symlink()`` now returns ``False`` for the root and for
missing paths instead of raising ``KeyError``, matching
``pathlib.Path`` semantics.




