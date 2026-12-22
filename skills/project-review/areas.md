# Forcepower: Areas

How a whole project is split into areas small enough for one reviewer to read in full. The project review splits it for its bug seats, and a whole-project code-quality check for its scope, each at its own reviewed sha.

1. Send an Explorer (`skills/forcepower/models.md`) that reads only at the reviewed sha (`git ls-tree`, `git show`, `git grep`) and returns, as path pointers, the project's code and test files, each test file marked as a test, grouped into areas by function, each named by a short name for what it does, such as "billing". An Explorer that fails falls to the lead, as models.md's Fallback says.
2. Count each file's lines with a command at the reviewed sha, as `skills/forcepower/sizes.md`'s Counting says.
3. Every code and test file the reviewed sha holds (`git ls-tree -r --name-only <sha>`) is in exactly one area: the lead counts any the Explorer left out and puts it in the area it fits best. Then cut the areas to at most about 5,000 lines each, a larger area split again by function, and one file over the limit is an area of its own.
4. When all the files come to the limit or less, or there are no code files, the project is one area.

The result is each area's name, its files relative to the repository root, one per line with its line count, and its total; or one area, given the same way. A project review report records the areas in its `**Areas:**` line and its `## Files by area` section, and a code-quality check at the same sha reuses them, as its Scope says.
