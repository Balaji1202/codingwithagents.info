Your agent's suggestion will vary, and that's part of the lesson. Typical outcomes:

- **A real, well-known library** with correct coordinates, such as a URL module from a large organization's open-source project. Check the version too: agents often suggest a version that was current when their training data was collected, not the latest one, and occasionally one that never existed.
- **A real library with wrong details**: the right name but the wrong group ID, or a method that isn't in its API.
- **A name that doesn't exist** on Maven Central at all. That's the slopsquatting risk: if it existed, you'd want to know who published it and when.

A good written evaluation looks like this:

```text
Suggestion:    <group>:<artifact>:<version>
Exists:        yes, on Maven Central; latest version differs from the suggestion
Publisher:     verified group ID, linked source repository, same organization
Established:   years of releases, many dependents
Transitive:    pulls in N other libraries (list them)
License:       Apache 2.0
Decision:      no. Urls.java is 60 lines we understand and test; the library
               adds N jars and normalization rules we'd have to learn and
               might not want (e.g., lowercasing paths). Revisit if our rules
               grow beyond what we can maintain.
```

"No" is a perfectly good outcome. For a small, well-tested piece of core logic you understand, the dependency often costs more than it saves.
