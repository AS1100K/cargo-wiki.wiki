# cargo_wiki


# Configuration

```rust
pub struct Configuration {
	pub package: String,
	pub workspace: bool,
	pub features: String,
	pub all_features: bool,
	pub no_default_features: bool,
	pub document_private_items: bool,
	pub no_deps: bool,
	pub markdown_flavor: MarkdownFlavor,
	pub structure: WikiStructure,
}
```
## Fields
- `package` : `String`

	The package to document. See [cargo-pkgid](https://doc.rust-lang.org/cargo/commands/cargo-pkgid.html)
for the SPEC format.
- `workspace` : `bool`
- `features` : `String`

	Space or comma separated list of features to activate. Features of workspace members may be
enabled with package-name/feature-name syntax. This flag may be specified multiple times,
which enables all specified features.
- `all_features` : `bool`

	Activate all available features of all selected packages.
- `no_default_features` : `bool`

	Do not activate the default feature of the selected packages.
- `document_private_items` : `bool`
- `no_deps` : `bool`
- `markdown_flavor` : `MarkdownFlavor`
- `structure` : `WikiStructure`

## Modules

- [`_examples`](./_examples/README.md)
- [`generators`](./generators/README.md)
- [`rust_doc`](./rust_doc/README.md)
- [`wiki`](./wiki/README.md)
## Structs

- [`Configuration`](#Configuration)
