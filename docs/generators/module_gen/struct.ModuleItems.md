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
