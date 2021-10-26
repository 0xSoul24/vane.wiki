**Q: I can't use vanilla minecraft commands as OP (Or: How do I grant all vanilla minecraft permissions when using vane-permissions)**

**A:** Add the specific minecraft permission you desire to a group of your choice in `vane-permissions/config.yml`.
You can view all available permissions with `perm list permissions`. To grant every minecraft permissions,
you can add the permission `minecraft`. For craftbukkit specific commands you can use `craftbukkit`.

Example:

```yaml
groups:
  user:
    # [...]
    - minecraft.command.give # Only allow usage of the /give command
  admin:
    # [...]
    - minecraft.command # Allow access to every minecraft vanilla command
    - minecraft # Allow access to every minecraft vanilla command and utilities (commandblocks, ...)
```

**Q: How do I modify a certain message in a specific language file?**

**A:** Do NOT edit a file like `lang-en.yml` directly. It may be overwritten in any future update. Instead do the following:
1. Copy the language file you want to customize, and name it so it comes afterwards in a lexicographical order (e.g. `lang-en.yml -> lang-zzz-en.yml`)
2. Change the messages of your choice in the new file, but do NOT change `resource_pack_lang_code`.
3. Regenerate the resource pack