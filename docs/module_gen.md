# module_gen


# ModuleItems

```rust
pub struct ModuleItems<'a> {
	pub modules: Vec<ModuleField<'a>>,
	pub traits: Vec<ModuleField<'a>>,
	pub functions: Vec<ModuleField<'a>>,
	pub macros: Vec<ModuleField<'a>>,
	pub re_exports: Vec<ModuleField<'a>>,
	pub structs: Vec<ModuleField<'a>>,
	pub enums: Vec<ModuleField<'a>>,
	pub consts: Vec<ModuleField<'a>>,
}
```
## Fields
- `modules` : `Vec<ModuleField<'a>>`
- `traits` : `Vec<ModuleField<'a>>`
- `functions` : `Vec<ModuleField<'a>>`
- `macros` : `Vec<ModuleField<'a>>`
- `re_exports` : `Vec<ModuleField<'a>>`
- `structs` : `Vec<ModuleField<'a>>`
- `enums` : `Vec<ModuleField<'a>>`
- `consts` : `Vec<ModuleField<'a>>`

# ModuleField

```rust
pub struct ModuleField<'a> {
	pub name: &'a str,
	pub link: String,
	pub description: &'a str,
}
```
## Fields
- `name` : `&'a str`
- `link` : `String`
- `description` : `&'a str`

# ModuleGenerator

```rust
pub struct ModuleGenerator<'a> {
	pub configuration: &'a crate::Configuration,
	pub prefix_path: String,
	pub module_file_name: &'a str,
	pub root_item: &'a rustdoc_types::Item,
	pub index: &'a crate::generators::Index,
	pub paths: &'a crate::generators::Paths,
	pub external_crate: &'a crate::generators::ExternalCrates,
}
```
## Fields
- `configuration` : `&'a crate::Configuration`
- `prefix_path` : `String`
- `module_file_name` : `&'a str`
- `root_item` : `&'a rustdoc_types::Item`
- `index` : `&'a crate::generators::Index`
- `paths` : `&'a crate::generators::Paths`
- `external_crate` : `&'a crate::generators::ExternalCrates`
## Structs

- [`ModuleItems`](#ModuleItems)
- [`ModuleField`](#ModuleField)
- [`ModuleGenerator`](#ModuleGenerator)
