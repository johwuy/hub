# Repository instructions

## Blog post titles and routes

- Every post under `src/content/blog/<slug>/index.md` must use a `<slug>` derived from its YAML `title` value.
- Derive the slug by lowercasing the title, replacing spaces and punctuation with single hyphens, collapsing repeated hyphens, and removing leading or trailing hyphens.
- The post directory and public URL must use that exact slug: `src/content/blog/<slug>/index.md` and `/blog/<slug>/`.
- When a title changes, rename the post directory and update any internal references so the slug and public URL remain synchronized with the title.
- Run the site build after adding or renaming a post to verify the generated route.

Example: `title: "Designing a Provenance-Preserving Pipeline for My Journal"` maps to `designing-a-provenance-preserving-pipeline-for-my-journal` and `/blog/designing-a-provenance-preserving-pipeline-for-my-journal/`.
