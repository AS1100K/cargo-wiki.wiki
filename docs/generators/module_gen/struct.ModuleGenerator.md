# ModuleGenerator

```rust
pub struct ModuleGenerator<'a> {
	pub prefix_path: String,
	pub module_file_name: &'a str,
	pub root_item: &'a rustdoc_types::Item,
	pub index: &'a crate::generators::Index,
	pub paths: &'a crate::generators::Paths,
	pub external_crate: &'a crate::generators::ExternalCrates,
}
```
## Fields
- `prefix_path` : `String`
- `module_file_name` : `&'a str`
- `root_item` : `&'a rustdoc_types::Item`
- `index` : `&'a crate::generators::Index`
- `paths` : `&'a crate::generators::Paths`
- `external_crate` : `&'a crate::generators::ExternalCrates`
