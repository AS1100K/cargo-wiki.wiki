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
}
```
## Fields
- `package` : `String`
- `workspace` : `bool`
- `features` : `String`
- `all_features` : `bool`
- `no_default_features` : `bool`
- `document_private_items` : `bool`
- `no_deps` : `bool`
- `markdown_flavor` : `MarkdownFlavor`
