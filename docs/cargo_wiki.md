# cargo_wiki 


## Modules

- [`_examples`](./_examples/README.md)
- [`generators`](./generators/README.md)
- [`rust_doc`](./rust_doc/README.md)
- [`wiki`](./wiki/README.md)
## Structs

- [`Configuration`](./struct.Configuration.md)

## Configuration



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


# _examples 


## Modules

- [`struct_examples`](./struct_examples/README.md)

	Generics are mostly tested here


# struct_examples 

## Structs

- [`UnitStruct`](./struct.UnitStruct.md)
- [`TupleStruct`](./struct.TupleStruct.md)
- [`Basic`](./struct.Basic.md)
- [`ComplexStruct`](./struct.ComplexStruct.md)
- [`PredicateStruct`](./struct.PredicateStruct.md)
- [`HRTBPredicateStruct`](./struct.HRTBPredicateStruct.md)

	Uses Higher-Rank Trait Bounds (HRTBs)

## UnitStruct



```rust
pub struct UnitStruct;
```


## TupleStruct



```rust
pub struct TupleStruct(/* private field */, /* private field */)
```


## Basic



```rust
pub struct Basic {
	pub type_: String,
	pub type: String,
}
```

## Fields

- `type_` : `String`
- `type` : `String`

## ComplexStruct



```rust
pub struct ComplexStruct<'a, T: 'a + ?Sized, U: Default = i32> {
	pub reference: &'a T,
	pub value: U,
	pub slice: &'a [u32; 50],
}
```

## Fields

- `reference` : `&'a T`

	This is a reference
- `value` : `U`
- `slice` : `&'a [u32; 50]`

## PredicateStruct



```rust
pub struct PredicateStruct<'a, T, U>
where
	T: 'a + ?Sized,
	U: Default
{	pub reference: &'a T,
	pub value: U,
	/* private fields */
}
```

## Fields

- `reference` : `&'a T`
- `value` : `U`

## HRTBPredicateStruct



```rust
pub struct HRTBPredicateStruct<'a, T, U, F>
where
	for<'b> T: 'b + ?Sized,
	U: Default,
	F: FnFn(&'a T) -> U
{	pub reference: &'a T,
	pub value: U,
	pub transformer: F,
	/* private fields */
}
```

## Fields

- `reference` : `&'a T`
- `value` : `U`
- `transformer` : `F`


---



# generators 


## Modules

- [`generic_gen`](./generic_gen/README.md)
- [`module_gen`](./module_gen/README.md)
- [`struct_gen`](./struct_gen/README.md)
- [`type_gen`](./type_gen/README.md)
- [`visibility_gen`](./visibility_gen/README.md)


# generic_gen 

## Structs

- [`GenericGenerator`](./struct.GenericGenerator.md)

## GenericGenerator



```rust
pub struct GenericGenerator;
```



---



# module_gen 

## Structs

- [`ModuleItems`](./struct.ModuleItems.md)
- [`ModuleField`](./struct.ModuleField.md)
- [`ModuleDocumentation`](./struct.ModuleDocumentation.md)
- [`ModuleContent`](./struct.ModuleContent.md)
- [`InnerModuleContent`](./struct.InnerModuleContent.md)
- [`ModuleGenerator`](./struct.ModuleGenerator.md)

## ModuleItems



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

## ModuleField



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

## ModuleDocumentation



```rust
pub struct ModuleDocumentation<'a> {
	pub file_path: String,
	pub title: &'a str,
	pub module_items: ModuleItems<'a>,
	pub content: Vec<ModuleContent<'a>>,
	pub inner_modules: Vec<ModuleDocumentation<'a>>,
}
```

## Fields

- `file_path` : `String`
- `title` : `&'a str`
- `module_items` : `ModuleItems<'a>`
- `content` : `Vec<ModuleContent<'a>>`
- `inner_modules` : `Vec<ModuleDocumentation<'a>>`

## ModuleContent



```rust
pub struct ModuleContent<'a> {
	pub file_path: String,
	pub kind: rustdoc_types::ItemKind,
	pub title: &'a str,
	pub inner: Vec<InnerModuleContent>,
}
```

## Fields

- `file_path` : `String`
- `kind` : `rustdoc_types::ItemKind`
- `title` : `&'a str`
- `inner` : `Vec<InnerModuleContent>`

## InnerModuleContent



```rust
pub struct InnerModuleContent {
	pub title: String,
	pub content: String,
}
```

## Fields

- `title` : `String`
- `content` : `String`

## ModuleGenerator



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


---



# struct_gen 

## Structs

- [`StructGenerator`](./struct.StructGenerator.md)

## StructGenerator



```rust
pub struct StructGenerator;
```



---



# type_gen 

## Structs

- [`TypeGenerator`](./struct.TypeGenerator.md)

## TypeGenerator



```rust
pub struct TypeGenerator;
```



---



# visibility_gen 

## Structs

- [`VisibilityGenerator`](./struct.VisibilityGenerator.md)

## VisibilityGenerator



```rust
pub struct VisibilityGenerator;
```



---



# rust_doc 



---



# wiki 


## Modules

- [`generator`](./generator/README.md)


# generator 

