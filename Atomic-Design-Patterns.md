# What is Atomic Design
Atomic Design is a kind of design pattern.

See: https://atomicdesign.bradfrost.com/table-of-contents/ for detail


# Architecture
`components` directory has `atoms` , `molecules` ,and `organisms` directoies.

### Atoms
`atoms` directory includes the foundational building blocks, such as `checkbox`, `Button`, `Image`, and so on.

### Molecules
`molecules` directory includes groups of atoms bonded together, such as `CheckboxGroup`, `SearchBar`.

### Organisms
`organisms` directory includes complex UI components composed of groups of molecules and/or atoms.
In this case, we have `Navigation`, `Filter`,`ListItem`, and so on.

## Others
TODO:

It's clearer to create `template` for managing `Cast` page and `Episode` page, because both have a similar design.