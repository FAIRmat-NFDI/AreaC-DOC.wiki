Just to follow up on the issue of resolving a file path. Apparently, `mkdocs` has some flexibility in how it resolves the paths on  **local** server (web servers, like Github deployments may have some of these options disabled), i.e.:

1. **Loose Path Resolution:** When running MkDocs locally with `mkdocs serve`, the development server might not enforce strict path resolution. This means if you have slightly incorrect paths in your Markdown, the server could still resolve them to the correct files. For instance, it might ignore trailing slashes, repeated slashes (`//`), or even case differences on case-insensitive file systems.

2.  **Auto-Routing to Index Pages:** Some local development servers automatically route directory paths to index files within those directories. So if you have a link to a directory, the server might serve the index.html in that directory without you having to specify the file explicitly.

3.  **Caching Mechanisms:** Development servers may also have more aggressive caching or stateful serving, which could serve a file that's been moved or renamed without updating the path in the Markdown file—because the file still exists in the server's memory, despite the file path being outdated.

4. **Serving Built Assets:** MkDocs's server will build your Markdown files into HTML on the fly. It may be tolerant of files not yet built or updated, serving the last generated version of the file, which could give the impression that different paths are working when, in fact, it's serving cached versions.

The default absolute root is `docs` (no need to repeat it), unless altered in `mkdocs.yml`.
For relative paths, `..` can mean either outside of this document (i.e. still inside the same folder) or 1 folder layer up...
To be sure, use `mkdocs serve --verbose` to resolve any `404` messages. The `verbose` option will show how the file path is interpreted.