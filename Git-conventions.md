This document describes git conventions for the LIMO project. In order to push work correctly and in an understandable way.

### Always prepend JIRA id

Always prepent the JIRA id to your commit, like `LIMO-196`.

### Format

Write the commit message in presence form to state what this commit *does*.

Bad example:

```
Added gson to support serialization of objects
```

Good example:

```
Add support for gson to support serialization of objects
```
### Content

Always describe what you did. Do not end the commit message with a `.` because it should not be understood as a sentence. If you want to explain more in detail, begin a new paragraph. 

Example:

```
LIMO-192: support .tsd format in order to load subtypes

This requires re-installing the loaders because subtypes are not parents.
```

### Split commits

Always avoid large commits. Move code formatting in own commits and document what you did by using a short description.