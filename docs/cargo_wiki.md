# cargo_wiki 


## Modules

- [`_examples`](./_examples/README.md)
- [`blocks`](./blocks/README.md)
- [`generators`](./generators/README.md)
- [`rust_doc`](./rust_doc/README.md)
- [`wiki`](./wiki/README.md)

## Structs

- [`Configuration`](./struct.Configuration.md)

## Enums

- [`MarkdownFlavor`](./enum.MarkdownFlavor.md)

	Markdown Flavor to be used
- [`WikiStructure`](./enum.WikiStructure.md)

	Structure of the wiki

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
	pub default_link_file_extension: String,
	pub default_module_file_name: String,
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
- `default_link_file_extension` : `String`

	Sets the default file extension that will be used for all
links. This doesn't change file type.
- `default_module_file_name` : `String`

	Sets the default file name for module files




## Trait Implementations

`impl<T> Borrow<T> for Configuration
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Configuration
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Configuration
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Configuration`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Configuration
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Configuration
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Configuration
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Parser for Configuration`

`impl CommandFactory for Configuration`

```rust
fn command<'b>() -> Command;
```

```rust
fn command_for_update<'b>() -> Command;
```

`impl FromArgMatches for Configuration`

```rust
fn from_arg_matches(__clap_arg_matches: &ArgMatches) -> Result<Self, Error>;
```

```rust
fn from_arg_matches_mut(__clap_arg_matches: &mut ArgMatches) -> Result<Self, Error>;
```

```rust
fn update_from_arg_matches(self: &mut Self, __clap_arg_matches: &ArgMatches) -> Result<(), Error>;
```

```rust
fn update_from_arg_matches_mut(self: &mut Self, __clap_arg_matches: &mut ArgMatches) -> Result<(), Error>;
```

`impl Args for Configuration`

```rust
fn group_id() -> Option<Id>;
```

```rust
fn augment_args<'b>(__clap_app: Command) -> Command;
```

```rust
fn augment_args_for_update<'b>(__clap_app: Command) -> Command;
```

`impl Debug for Configuration`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```



## Auto Trait Implementations

`impl Send for Configuration`

`impl Sync for Configuration`

`impl Freeze for Configuration`

`impl Unpin for Configuration`

`impl UnwindSafe for Configuration`

`impl RefUnwindSafe for Configuration`


## MarkdownFlavor



```rust
pub enum MarkdownFlavor {
	GitHub,
	GitLab,
}
```

Markdown Flavor to be used

## Variants

- `GitHub`

	GitHub Markdown Flavor
- `GitLab`

	GitLab Markdown Flavor




## Trait Implementations

`impl<T> Borrow<T> for MarkdownFlavor
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for MarkdownFlavor
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for MarkdownFlavor
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for MarkdownFlavor
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for MarkdownFlavor`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for MarkdownFlavor
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for MarkdownFlavor
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for MarkdownFlavor
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for MarkdownFlavor
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl Debug for MarkdownFlavor`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl ValueEnum for MarkdownFlavor`

```rust
fn value_variants<'a>() -> &'a [Self];
```

```rust
fn to_possible_value<'a>(self: &Self) -> Option<PossibleValue>;
```

`impl Clone for MarkdownFlavor`

```rust
fn clone(self: &Self) -> MarkdownFlavor;
```

`impl StructuralPartialEq for MarkdownFlavor`

`impl PartialEq for MarkdownFlavor`

```rust
fn eq(self: &Self, other: &MarkdownFlavor) -> bool;
```



## Auto Trait Implementations

`impl Send for MarkdownFlavor`

`impl Sync for MarkdownFlavor`

`impl Freeze for MarkdownFlavor`

`impl Unpin for MarkdownFlavor`

`impl UnwindSafe for MarkdownFlavor`

`impl RefUnwindSafe for MarkdownFlavor`


## WikiStructure



```rust
pub enum WikiStructure {
	Directory,
	SingleFile,
}
```

Structure of the wiki

## Variants

- `Directory`

	Structure via directory. This will create multiple directories.
- `SingleFile`

	A Single file for the entire crate.




## Trait Implementations

`impl<T> Borrow<T> for WikiStructure
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for WikiStructure
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for WikiStructure
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for WikiStructure
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for WikiStructure`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for WikiStructure
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for WikiStructure
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for WikiStructure
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for WikiStructure
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl Debug for WikiStructure`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl ValueEnum for WikiStructure`

```rust
fn value_variants<'a>() -> &'a [Self];
```

```rust
fn to_possible_value<'a>(self: &Self) -> Option<PossibleValue>;
```

`impl Clone for WikiStructure`

```rust
fn clone(self: &Self) -> WikiStructure;
```

`impl StructuralPartialEq for WikiStructure`

`impl PartialEq for WikiStructure`

```rust
fn eq(self: &Self, other: &WikiStructure) -> bool;
```



## Auto Trait Implementations

`impl Send for WikiStructure`

`impl Sync for WikiStructure`

`impl Freeze for WikiStructure`

`impl Unpin for WikiStructure`

`impl UnwindSafe for WikiStructure`

`impl RefUnwindSafe for WikiStructure`



# _examples 


## Modules

- [`struct_examples`](./struct_examples/README.md)

	Generics are mostly tested here
- [`enum_examples`](./enum_examples/README.md)

	Enum are tested here


# struct_examples 


## Structs

- [`UnitStruct`](./struct.UnitStruct.md)
- [`TupleStruct`](./struct.TupleStruct.md)
- [`Basic`](./struct.Basic.md)

	This is a very basic struct
- [`ComplexStruct`](./struct.ComplexStruct.md)
- [`PredicateStruct`](./struct.PredicateStruct.md)
- [`HRTBPredicateStruct`](./struct.HRTBPredicateStruct.md)

	Uses Higher-Rank Trait Bounds (HRTBs)

## UnitStruct



```rust
pub struct UnitStruct;
```







## Trait Implementations

`impl<T> Borrow<T> for UnitStruct
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for UnitStruct
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for UnitStruct
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for UnitStruct`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for UnitStruct
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for UnitStruct
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for UnitStruct
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for UnitStruct`

`impl Sync for UnitStruct`

`impl Freeze for UnitStruct`

`impl Unpin for UnitStruct`

`impl UnwindSafe for UnitStruct`

`impl RefUnwindSafe for UnitStruct`


## TupleStruct



```rust
pub struct TupleStruct(/* private field */, /* private field */)
```







## Trait Implementations

`impl<T> Borrow<T> for TupleStruct
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for TupleStruct
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for TupleStruct
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for TupleStruct`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for TupleStruct
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for TupleStruct
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for TupleStruct
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for TupleStruct`

`impl Sync for TupleStruct`

`impl Freeze for TupleStruct`

`impl Unpin for TupleStruct`

`impl UnwindSafe for TupleStruct`

`impl RefUnwindSafe for TupleStruct`


## Basic



```rust
pub struct Basic {
	pub type_: String,
	pub type: String,
}
```

This is a very basic struct

## Fields

- `type_` : `String`
- `type` : `String`




## Trait Implementations

`impl<T> Borrow<T> for Basic
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Basic
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Basic
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Basic`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Basic
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Basic
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Basic
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for Basic`

`impl Sync for Basic`

`impl Freeze for Basic`

`impl Unpin for Basic`

`impl UnwindSafe for Basic`

`impl RefUnwindSafe for Basic`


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




## Trait Implementations

`impl<T> Borrow<T> for ComplexStruct<'a, T, U>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ComplexStruct<'a, T, U>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for ComplexStruct<'a, T, U>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ComplexStruct<'a, T, U>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ComplexStruct<'a, T, U>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ComplexStruct<'a, T, U>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ComplexStruct<'a, T, U>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl<'a, T, U> Send for ComplexStruct<'a, T, U>
where
	U: Send,
	T: Sync + ?Sized`

`impl<'a, T, U> Sync for ComplexStruct<'a, T, U>
where
	U: Sync,
	T: Sync + ?Sized`

`impl<'a, T, U> Freeze for ComplexStruct<'a, T, U>
where
	U: Freeze,
	T: ?Sized`

`impl<'a, T, U> Unpin for ComplexStruct<'a, T, U>
where
	U: Unpin,
	T: ?Sized`

`impl<'a, T, U> UnwindSafe for ComplexStruct<'a, T, U>
where
	U: UnwindSafe,
	T: RefUnwindSafe + ?Sized`

`impl<'a, T, U> RefUnwindSafe for ComplexStruct<'a, T, U>
where
	U: RefUnwindSafe,
	T: RefUnwindSafe + ?Sized`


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




## Trait Implementations

`impl<T> Borrow<T> for PredicateStruct<'a, T, U>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for PredicateStruct<'a, T, U>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for PredicateStruct<'a, T, U>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for PredicateStruct<'a, T, U>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for PredicateStruct<'a, T, U>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for PredicateStruct<'a, T, U>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for PredicateStruct<'a, T, U>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl<'a, T, U> Send for PredicateStruct<'a, T, U>
where
	U: Send,
	T: Sync + ?Sized`

`impl<'a, T, U> Sync for PredicateStruct<'a, T, U>
where
	U: Sync,
	T: Sync + ?Sized`

`impl<'a, T, U> Freeze for PredicateStruct<'a, T, U>
where
	U: Freeze,
	T: ?Sized`

`impl<'a, T, U> Unpin for PredicateStruct<'a, T, U>
where
	U: Unpin,
	T: ?Sized`

`impl<'a, T, U> UnwindSafe for PredicateStruct<'a, T, U>
where
	U: UnwindSafe,
	T: RefUnwindSafe + ?Sized`

`impl<'a, T, U> RefUnwindSafe for PredicateStruct<'a, T, U>
where
	U: RefUnwindSafe,
	T: RefUnwindSafe + ?Sized`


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

Uses Higher-Rank Trait Bounds (HRTBs)

## Fields

- `reference` : `&'a T`
- `value` : `U`
- `transformer` : `F`




## Trait Implementations

`impl<T> Borrow<T> for HRTBPredicateStruct<'a, T, U, F>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for HRTBPredicateStruct<'a, T, U, F>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for HRTBPredicateStruct<'a, T, U, F>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for HRTBPredicateStruct<'a, T, U, F>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for HRTBPredicateStruct<'a, T, U, F>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for HRTBPredicateStruct<'a, T, U, F>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for HRTBPredicateStruct<'a, T, U, F>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl<'a, T, U, F> Send for HRTBPredicateStruct<'a, T, U, F>
where
	U: Send,
	F: Send,
	T: Sync + ?Sized`

`impl<'a, T, U, F> Sync for HRTBPredicateStruct<'a, T, U, F>
where
	U: Sync,
	F: Sync,
	T: Sync + ?Sized`

`impl<'a, T, U, F> Freeze for HRTBPredicateStruct<'a, T, U, F>
where
	U: Freeze,
	F: Freeze,
	T: ?Sized`

`impl<'a, T, U, F> Unpin for HRTBPredicateStruct<'a, T, U, F>
where
	U: Unpin,
	F: Unpin,
	T: ?Sized`

`impl<'a, T, U, F> UnwindSafe for HRTBPredicateStruct<'a, T, U, F>
where
	U: UnwindSafe,
	F: UnwindSafe,
	T: RefUnwindSafe + ?Sized`

`impl<'a, T, U, F> RefUnwindSafe for HRTBPredicateStruct<'a, T, U, F>
where
	U: RefUnwindSafe,
	F: RefUnwindSafe,
	T: RefUnwindSafe + ?Sized`



---



# enum_examples 


## Enums

- [`Direction`](./enum.Direction.md)

	An enumeration for directions
- [`TrafficLight`](./enum.TrafficLight.md)

	An enumeration for traffic light states
- [`Weather`](./enum.Weather.md)

	An enumeration representing different types of wea
- [`Status`](./enum.Status.md)

	An enumeration for result status

## Direction



```rust
pub enum Direction {
	North,
	South,
	East,
	West,
}
```

An enumeration for directions

## Variants

- `North`

	Points North
- `South`

	Points South
- `East`

	Points East
- `West`

	Points West




## Trait Implementations

`impl<T> Borrow<T> for Direction
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Direction
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Direction
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Direction`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Direction
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Direction
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Direction
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Debug for Direction`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl StructuralPartialEq for Direction`

`impl PartialEq for Direction`

```rust
fn eq(self: &Self, other: &Direction) -> bool;
```



## Auto Trait Implementations

`impl Send for Direction`

`impl Sync for Direction`

`impl Freeze for Direction`

`impl Unpin for Direction`

`impl UnwindSafe for Direction`

`impl RefUnwindSafe for Direction`


## TrafficLight



```rust
pub enum TrafficLight {
	Red,
	Yellow,
	Green,
}
```

An enumeration for traffic light states

## Variants

- `Red`

	Red light - Stop
- `Yellow`

	Yellow light - Caution
- `Green`

	Green light - Go




## Trait Implementations

`impl<T> Borrow<T> for TrafficLight
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for TrafficLight
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for TrafficLight
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for TrafficLight`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for TrafficLight
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for TrafficLight
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for TrafficLight
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Debug for TrafficLight`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```



## Auto Trait Implementations

`impl Send for TrafficLight`

`impl Sync for TrafficLight`

`impl Freeze for TrafficLight`

`impl Unpin for TrafficLight`

`impl UnwindSafe for TrafficLight`

`impl RefUnwindSafe for TrafficLight`


## Weather



```rust
pub enum Weather {
	Sunny(0),
	Rainy(0),
	Cloudy,
	Snowy(0),
}
```

An enumeration representing different types of weather

## Variants

- `Sunny`

	Sunny weather with optional temperature
- `Rainy`

	Rainy weather with precipitation amount
- `Cloudy`

	Cloudy weather
- `Snowy`

	Snowy weather with snowfall amount




## Trait Implementations

`impl<T> Borrow<T> for Weather
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Weather
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Weather
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Weather`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Weather
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Weather
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Weather
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Debug for Weather`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```



## Auto Trait Implementations

`impl Send for Weather`

`impl Sync for Weather`

`impl Freeze for Weather`

`impl Unpin for Weather`

`impl UnwindSafe for Weather`

`impl RefUnwindSafe for Weather`


## Status



```rust
pub enum Status<T, E> {
	Success(0),
	Failure(0),
	Pending,
}
```

An enumeration for result status

## Variants

- `Success`

	Operation succeeded with value
- `Failure`

	Operation failed with error
- `Pending`

	Operation pending




## Trait Implementations

`impl<T> Borrow<T> for Status<T, E>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Status<T, E>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Status<T, E>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Status<T, E>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Status<T, E>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Status<T, E>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Status<T, E>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T: Debug, E: Debug> Debug for Status<T, E>`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```



## Auto Trait Implementations

`impl<T, E> Send for Status<T, E>
where
	T: Send,
	E: Send`

`impl<T, E> Sync for Status<T, E>
where
	T: Sync,
	E: Sync`

`impl<T, E> Freeze for Status<T, E>
where
	T: Freeze,
	E: Freeze`

`impl<T, E> Unpin for Status<T, E>
where
	T: Unpin,
	E: Unpin`

`impl<T, E> UnwindSafe for Status<T, E>
where
	T: UnwindSafe,
	E: UnwindSafe`

`impl<T, E> RefUnwindSafe for Status<T, E>
where
	T: RefUnwindSafe,
	E: RefUnwindSafe`



---



# blocks 


## Modules

- [`inline`](./inline/README.md)

## Structs

- [`EmptyElement`](./struct.EmptyElement.md)
- [`NLines`](./struct.NLines.md)
- [`ListBlock`](./struct.ListBlock.md)
- [`DropDown`](./struct.DropDown.md)

## EmptyElement



```rust
pub struct EmptyElement;
```







## Trait Implementations

`impl<T> Borrow<T> for EmptyElement
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for EmptyElement
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for EmptyElement
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for EmptyElement`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for EmptyElement
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for EmptyElement
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for EmptyElement
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for EmptyElement`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl Send for EmptyElement`

`impl Sync for EmptyElement`

`impl Freeze for EmptyElement`

`impl Unpin for EmptyElement`

`impl UnwindSafe for EmptyElement`

`impl RefUnwindSafe for EmptyElement`


## NLines



```rust
pub struct NLines(/* private field */)
```





## Implementations

```rust
fn new(n_lines: u8) -> Self;
```



## Trait Implementations

`impl<T> Borrow<T> for NLines
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for NLines
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for NLines
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for NLines`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for NLines
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for NLines
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for NLines
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for NLines`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl Send for NLines`

`impl Sync for NLines`

`impl Freeze for NLines`

`impl Unpin for NLines`

`impl UnwindSafe for NLines`

`impl RefUnwindSafe for NLines`


## ListBlock



```rust
pub struct ListBlock {
	/* private fields */
}
```





## Implementations

```rust
fn new_ordered_list() -> Self;
```

```rust
fn new_unordered_list() -> Self;
```

```rust
fn push<N, D>(self: &mut Self, item_name: N, item_description: D)
where
	N: ToMarkdown + 'static,
	D: ToMarkdown + 'static;
```

```rust
fn push_c<N, D>(self: Self, item_name: N, item_description: D) -> Self
where
	N: ToMarkdown + 'static,
	D: ToMarkdown + 'static;
```



## Trait Implementations

`impl<T> Borrow<T> for ListBlock
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ListBlock
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for ListBlock
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ListBlock`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ListBlock
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ListBlock
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ListBlock
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for ListBlock`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl !Send for ListBlock`

`impl !Sync for ListBlock`

`impl Freeze for ListBlock`

`impl Unpin for ListBlock`

`impl !UnwindSafe for ListBlock`

`impl !RefUnwindSafe for ListBlock`


## DropDown



```rust
pub struct DropDown {
	/* private fields */
}
```





## Implementations

```rust
fn new_closed<S, I>(summary: S, inner: I) -> Self
where
	S: ToMarkdown + 'static,
	I: ToMarkdown + 'static;
```

```rust
fn new_opened<S, I>(summary: S, inner: I) -> Self
where
	S: ToMarkdown + 'static,
	I: ToMarkdown + 'static;
```

```rust
fn push<S, I>(self: &mut Self, inner: I)
where
	S: ToMarkdown + 'static,
	I: ToMarkdown + 'static;
```

```rust
fn push_c<I>(self: Self, inner: I) -> Self
where
	I: ToMarkdown + 'static;
```



## Trait Implementations

`impl<T> Borrow<T> for DropDown
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for DropDown
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for DropDown
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for DropDown`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for DropDown
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for DropDown
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for DropDown
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for DropDown`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl !Send for DropDown`

`impl !Sync for DropDown`

`impl Freeze for DropDown`

`impl Unpin for DropDown`

`impl !UnwindSafe for DropDown`

`impl !RefUnwindSafe for DropDown`



# inline 


## Structs

- [`Space`](./struct.Space.md)
- [`Text`](./struct.Text.md)
- [`Bold`](./struct.Bold.md)
- [`Italic`](./struct.Italic.md)
- [`Underline`](./struct.Underline.md)
- [`CodeSpan`](./struct.CodeSpan.md)

## Space



```rust
pub struct Space(/* private field */)
```





## Implementations

```rust
fn new(n_times: u8) -> Self;
```



## Trait Implementations

`impl<T> Borrow<T> for Space
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Space
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Space
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Space`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Space
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Space
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Space
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for Space`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl Send for Space`

`impl Sync for Space`

`impl Freeze for Space`

`impl Unpin for Space`

`impl UnwindSafe for Space`

`impl RefUnwindSafe for Space`


## Text



```rust
pub struct Text(/* private field */)
```





## Implementations

```rust
fn new(text: String) -> Self;
```



## Trait Implementations

`impl<T> Borrow<T> for Text
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Text
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Text
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Text`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Text
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Text
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Text
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl From<String> for Text`

```rust
fn from(value: String) -> Self;
```

`impl From<&str> for Text`

```rust
fn from(value: &str) -> Self;
```

`impl ToMarkdown for Text`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl Send for Text`

`impl Sync for Text`

`impl Freeze for Text`

`impl Unpin for Text`

`impl UnwindSafe for Text`

`impl RefUnwindSafe for Text`


## Bold



```rust
pub struct Bold(/* private field */)
```





## Implementations

```rust
fn new<E>(element: E) -> Self
where
	E: ToMarkdown + 'static;
```

```rust
fn push<E>(self: &mut Self, element: E)
where
	E: ToMarkdown + 'static;
```

```rust
fn push_c<E>(self: Self, element: E) -> Self
where
	E: ToMarkdown + 'static;
```



## Trait Implementations

`impl<T> Borrow<T> for Bold
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Bold
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Bold
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Bold`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Bold
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Bold
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Bold
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for Bold`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl !Send for Bold`

`impl !Sync for Bold`

`impl Freeze for Bold`

`impl Unpin for Bold`

`impl !UnwindSafe for Bold`

`impl !RefUnwindSafe for Bold`


## Italic



```rust
pub struct Italic(/* private field */)
```





## Implementations

```rust
fn new<E>(element: E) -> Self
where
	E: ToMarkdown + 'static;
```

```rust
fn push<E>(self: &mut Self, element: E)
where
	E: ToMarkdown + 'static;
```

```rust
fn push_c<E>(self: Self, element: E) -> Self
where
	E: ToMarkdown + 'static;
```



## Trait Implementations

`impl<T> Borrow<T> for Italic
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Italic
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Italic
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Italic`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Italic
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Italic
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Italic
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for Italic`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl !Send for Italic`

`impl !Sync for Italic`

`impl Freeze for Italic`

`impl Unpin for Italic`

`impl !UnwindSafe for Italic`

`impl !RefUnwindSafe for Italic`


## Underline



```rust
pub struct Underline(/* private field */)
```





## Implementations

```rust
fn new<E>(element: E) -> Self
where
	E: ToMarkdown + 'static;
```

```rust
fn push<E>(self: &mut Self, element: E)
where
	E: ToMarkdown + 'static;
```

```rust
fn push_c<E>(self: Self, element: E) -> Self
where
	E: ToMarkdown + 'static;
```



## Trait Implementations

`impl<T> Borrow<T> for Underline
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for Underline
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for Underline
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for Underline`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for Underline
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for Underline
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for Underline
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl ToMarkdown for Underline`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl !Send for Underline`

`impl !Sync for Underline`

`impl Freeze for Underline`

`impl Unpin for Underline`

`impl !UnwindSafe for Underline`

`impl !RefUnwindSafe for Underline`


## CodeSpan



```rust
pub struct CodeSpan(/* private field */)
```





## Implementations

```rust
fn new(code: String) -> Self;
```



## Trait Implementations

`impl<T> Borrow<T> for CodeSpan
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for CodeSpan
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for CodeSpan
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for CodeSpan`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for CodeSpan
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for CodeSpan
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for CodeSpan
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl From<String> for CodeSpan`

```rust
fn from(value: String) -> Self;
```

`impl From<&str> for CodeSpan`

```rust
fn from(value: &str) -> Self;
```

`impl ToMarkdown for CodeSpan`

```rust
fn expects_new_line(self: &Self) -> bool;
```

```rust
fn to_markdown(self: &Self) -> String;
```



## Auto Trait Implementations

`impl Send for CodeSpan`

`impl Sync for CodeSpan`

`impl Freeze for CodeSpan`

`impl Unpin for CodeSpan`

`impl UnwindSafe for CodeSpan`

`impl RefUnwindSafe for CodeSpan`



---



# generators 


## Modules

- [`enum_gen`](./enum_gen/README.md)
- [`fn_gen`](./fn_gen/README.md)
- [`generic_gen`](./generic_gen/README.md)
- [`impls_gen`](./impls_gen/README.md)
- [`module_gen`](./module_gen/README.md)
- [`struct_gen`](./struct_gen/README.md)
- [`type_gen`](./type_gen/README.md)
- [`visibility_gen`](./visibility_gen/README.md)


# enum_gen 


## Structs

- [`EnumGenerator`](./struct.EnumGenerator.md)

## EnumGenerator



```rust
pub struct EnumGenerator;
```







## Trait Implementations

`impl<T> Borrow<T> for EnumGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for EnumGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for EnumGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for EnumGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for EnumGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for EnumGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for EnumGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Generator for EnumGenerator`

```rust
fn generate_page(item: &Item, index: &Index, paths: &Paths, external_crates: &ExternalCrates) -> Result<Vec<InnerModuleContent>>;
```



## Auto Trait Implementations

`impl Send for EnumGenerator`

`impl Sync for EnumGenerator`

`impl Freeze for EnumGenerator`

`impl Unpin for EnumGenerator`

`impl UnwindSafe for EnumGenerator`

`impl RefUnwindSafe for EnumGenerator`



---



# fn_gen 


## Structs

- [`FunctionGenerator`](./struct.FunctionGenerator.md)

## FunctionGenerator



```rust
pub struct FunctionGenerator;
```





## Implementations

```rust
fn generate_syntax(function: &Function, name: &str) -> Result<String>;
```



## Trait Implementations

`impl<T> Borrow<T> for FunctionGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for FunctionGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for FunctionGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for FunctionGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for FunctionGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for FunctionGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for FunctionGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for FunctionGenerator`

`impl Sync for FunctionGenerator`

`impl Freeze for FunctionGenerator`

`impl Unpin for FunctionGenerator`

`impl UnwindSafe for FunctionGenerator`

`impl RefUnwindSafe for FunctionGenerator`



---



# generic_gen 


## Structs

- [`GenericGenerator`](./struct.GenericGenerator.md)

## GenericGenerator



```rust
pub struct GenericGenerator;
```





## Implementations

```rust
fn generate_generics(generics: &Generics) -> Result<(, String)>;
```

```rust
fn generate_generic_params(generic_params: &Vec<GenericParamDef>) -> Result<String>;
```

```rust
fn generate_generic_bounds(bound: &GenericBound) -> Result<String>;
```

```rust
fn generate_generic_args(generic_args: &GenericArgs) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for GenericGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for GenericGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for GenericGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for GenericGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for GenericGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for GenericGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for GenericGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for GenericGenerator`

`impl Sync for GenericGenerator`

`impl Freeze for GenericGenerator`

`impl Unpin for GenericGenerator`

`impl UnwindSafe for GenericGenerator`

`impl RefUnwindSafe for GenericGenerator`



---



# impls_gen 


## Structs

- [`ImplsGenerator`](./struct.ImplsGenerator.md)

## ImplsGenerator



```rust
pub struct ImplsGenerator;
```





## Implementations

```rust
fn generate_impls(impls: &Vec<Id>, index: &Index) -> Result<[InnerModuleContent; 3]>;
```



## Trait Implementations

`impl<T> Borrow<T> for ImplsGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ImplsGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for ImplsGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ImplsGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ImplsGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ImplsGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ImplsGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for ImplsGenerator`

`impl Sync for ImplsGenerator`

`impl Freeze for ImplsGenerator`

`impl Unpin for ImplsGenerator`

`impl UnwindSafe for ImplsGenerator`

`impl RefUnwindSafe for ImplsGenerator`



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


## Implementations

```rust
fn generate_docs(self: &Self) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for ModuleItems<'a>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ModuleItems<'a>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for ModuleItems<'a>
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for ModuleItems<'a>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ModuleItems<'a>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ModuleItems<'a>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ModuleItems<'a>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ModuleItems<'a>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for ModuleItems<'a>
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl<'a> Default for ModuleItems<'a>`

```rust
fn default() -> ModuleItems<'a>;
```

`impl<'a> Debug for ModuleItems<'a>`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl<'a> Clone for ModuleItems<'a>`

```rust
fn clone(self: &Self) -> ModuleItems<'a>;
```



## Auto Trait Implementations

`impl<'a> Send for ModuleItems<'a>`

`impl<'a> Sync for ModuleItems<'a>`

`impl<'a> Freeze for ModuleItems<'a>`

`impl<'a> Unpin for ModuleItems<'a>`

`impl<'a> UnwindSafe for ModuleItems<'a>`

`impl<'a> RefUnwindSafe for ModuleItems<'a>`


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


## Implementations

```rust
fn to_string(self: &Self) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for ModuleField<'a>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ModuleField<'a>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for ModuleField<'a>
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for ModuleField<'a>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ModuleField<'a>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ModuleField<'a>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ModuleField<'a>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ModuleField<'a>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for ModuleField<'a>
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl<'a> Debug for ModuleField<'a>`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl<'a> Clone for ModuleField<'a>`

```rust
fn clone(self: &Self) -> ModuleField<'a>;
```



## Auto Trait Implementations

`impl<'a> Send for ModuleField<'a>`

`impl<'a> Sync for ModuleField<'a>`

`impl<'a> Freeze for ModuleField<'a>`

`impl<'a> Unpin for ModuleField<'a>`

`impl<'a> UnwindSafe for ModuleField<'a>`

`impl<'a> RefUnwindSafe for ModuleField<'a>`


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


## Implementations

```rust
fn generate_docs(self: &Self, configuration: &Configuration) -> Result<String>;
```



## Trait Implementations

`impl<T> Borrow<T> for ModuleDocumentation<'a>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ModuleDocumentation<'a>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for ModuleDocumentation<'a>
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for ModuleDocumentation<'a>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ModuleDocumentation<'a>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ModuleDocumentation<'a>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ModuleDocumentation<'a>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ModuleDocumentation<'a>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for ModuleDocumentation<'a>
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl<'a> Default for ModuleDocumentation<'a>`

```rust
fn default() -> ModuleDocumentation<'a>;
```

`impl<'a> Debug for ModuleDocumentation<'a>`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl<'a> Clone for ModuleDocumentation<'a>`

```rust
fn clone(self: &Self) -> ModuleDocumentation<'a>;
```



## Auto Trait Implementations

`impl<'a> Send for ModuleDocumentation<'a>`

`impl<'a> Sync for ModuleDocumentation<'a>`

`impl<'a> Freeze for ModuleDocumentation<'a>`

`impl<'a> Unpin for ModuleDocumentation<'a>`

`impl<'a> UnwindSafe for ModuleDocumentation<'a>`

`impl<'a> RefUnwindSafe for ModuleDocumentation<'a>`


## ModuleContent



```rust
pub struct ModuleContent<'a> {
	pub file_path: String,
	pub kind: ItemKind,
	pub title: &'a str,
	pub inner: Vec<InnerModuleContent>,
}
```



## Fields

- `file_path` : `String`
- `kind` : `ItemKind`
- `title` : `&'a str`
- `inner` : `Vec<InnerModuleContent>`


## Implementations

```rust
fn save_to_file(self: &Self) -> Result<()>;
```



## Trait Implementations

`impl<T> Borrow<T> for ModuleContent<'a>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ModuleContent<'a>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for ModuleContent<'a>
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for ModuleContent<'a>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ModuleContent<'a>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ModuleContent<'a>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ModuleContent<'a>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ModuleContent<'a>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for ModuleContent<'a>
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl<'a> Debug for ModuleContent<'a>`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl<'a> Clone for ModuleContent<'a>`

```rust
fn clone(self: &Self) -> ModuleContent<'a>;
```



## Auto Trait Implementations

`impl<'a> Send for ModuleContent<'a>`

`impl<'a> Sync for ModuleContent<'a>`

`impl<'a> Freeze for ModuleContent<'a>`

`impl<'a> Unpin for ModuleContent<'a>`

`impl<'a> UnwindSafe for ModuleContent<'a>`

`impl<'a> RefUnwindSafe for ModuleContent<'a>`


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


## Implementations

```rust
fn to_string(self: &Self) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for InnerModuleContent
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for InnerModuleContent
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T> CloneToUninit for InnerModuleContent
where
	T: Clone`

```rust
unsafe fn clone_to_uninit(self: &Self, dst: *mut u8);
```

`impl<T, U> Into<U> for InnerModuleContent
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for InnerModuleContent`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for InnerModuleContent
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for InnerModuleContent
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for InnerModuleContent
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl<T> ToOwned for InnerModuleContent
where
	T: Clone`

```rust
fn to_owned(self: &Self) -> T;
```

```rust
fn clone_into(self: &Self, target: &mut T);
```

`impl Debug for InnerModuleContent`

```rust
fn fmt(self: &Self, f: &mut Formatter<'_>) -> Result;
```

`impl Clone for InnerModuleContent`

```rust
fn clone(self: &Self) -> InnerModuleContent;
```



## Auto Trait Implementations

`impl Send for InnerModuleContent`

`impl Sync for InnerModuleContent`

`impl Freeze for InnerModuleContent`

`impl Unpin for InnerModuleContent`

`impl UnwindSafe for InnerModuleContent`

`impl RefUnwindSafe for InnerModuleContent`


## ModuleGenerator



```rust
pub struct ModuleGenerator<'a> {
	pub configuration: &'a Configuration,
	pub prefix_path: String,
	pub root_item: &'a Item,
	pub index: &'a Index,
	pub paths: &'a Paths,
	pub external_crate: &'a ExternalCrates,
}
```



## Fields

- `configuration` : `&'a Configuration`
- `prefix_path` : `String`
- `root_item` : `&'a Item`
- `index` : `&'a Index`
- `paths` : `&'a Paths`
- `external_crate` : `&'a ExternalCrates`


## Implementations

```rust
fn new(configuration: &'a Configuration, prefix_path: String, root_item: &'a Item, index: &'a Index, paths: &'a Paths, external_crate: &'a ExternalCrates) -> Self;
```

```rust
fn auto(self: Self) -> Result<ModuleDocumentation<'a>>;
```



## Trait Implementations

`impl<T> Borrow<T> for ModuleGenerator<'a>
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for ModuleGenerator<'a>
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for ModuleGenerator<'a>
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for ModuleGenerator<'a>`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for ModuleGenerator<'a>
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for ModuleGenerator<'a>
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for ModuleGenerator<'a>
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl<'a> Send for ModuleGenerator<'a>`

`impl<'a> Sync for ModuleGenerator<'a>`

`impl<'a> Freeze for ModuleGenerator<'a>`

`impl<'a> Unpin for ModuleGenerator<'a>`

`impl<'a> UnwindSafe for ModuleGenerator<'a>`

`impl<'a> RefUnwindSafe for ModuleGenerator<'a>`



---



# struct_gen 


## Structs

- [`StructGenerator`](./struct.StructGenerator.md)

## StructGenerator



```rust
pub struct StructGenerator;
```







## Trait Implementations

`impl<T> Borrow<T> for StructGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for StructGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for StructGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for StructGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for StructGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for StructGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for StructGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```

`impl Generator for StructGenerator`

```rust
/// Generate Code Syntax for `Struct`. See [Template.html](https://github.com/AS1100K/cargo-wiki/blob/main/Template.md#struct-syntax-block)
/// for more info.
fn generate_page(item: &Item, index: &Index, paths: &Paths, external_crates: &ExternalCrates) -> Result<Vec<InnerModuleContent>>;
```



## Auto Trait Implementations

`impl Send for StructGenerator`

`impl Sync for StructGenerator`

`impl Freeze for StructGenerator`

`impl Unpin for StructGenerator`

`impl UnwindSafe for StructGenerator`

`impl RefUnwindSafe for StructGenerator`



---



# type_gen 


## Structs

- [`TypeGenerator`](./struct.TypeGenerator.md)

## TypeGenerator



```rust
pub struct TypeGenerator;
```





## Implementations

```rust
fn type_to_string(type_: &Type) -> String;
```

```rust
fn path_to_string(path: &Path) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for TypeGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for TypeGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for TypeGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for TypeGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for TypeGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for TypeGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for TypeGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for TypeGenerator`

`impl Sync for TypeGenerator`

`impl Freeze for TypeGenerator`

`impl Unpin for TypeGenerator`

`impl UnwindSafe for TypeGenerator`

`impl RefUnwindSafe for TypeGenerator`



---



# visibility_gen 


## Structs

- [`VisibilityGenerator`](./struct.VisibilityGenerator.md)

## VisibilityGenerator



```rust
pub struct VisibilityGenerator;
```





## Implementations

```rust
fn generate_visibility(visibility: &Visibility) -> String;
```



## Trait Implementations

`impl<T> Borrow<T> for VisibilityGenerator
where
	T: ?Sized`

```rust
fn borrow(self: &Self) -> &T;
```

`impl<T> BorrowMut<T> for VisibilityGenerator
where
	T: ?Sized`

```rust
fn borrow_mut(self: &mut Self) -> &mut T;
```

`impl<T, U> Into<U> for VisibilityGenerator
where
	U: From<T>`

```rust
/// Calls `U::from(self)`.
/// 
/// That is, this conversion is whatever the implementation of
/// <code>[From]&lt;T&gt; for U</code> chooses to do.
fn into(self: Self) -> U;
```

`impl<T> From<T> for VisibilityGenerator`

```rust
/// Returns the argument unchanged.
fn from(t: T) -> T;
```

`impl<T, U> TryInto<U> for VisibilityGenerator
where
	U: TryFrom<T>`

```rust
fn try_into(self: Self) -> Result<U, >;
```

`impl<T, U> TryFrom<U> for VisibilityGenerator
where
	U: Into<T>`

```rust
fn try_from(value: U) -> Result<T, >;
```

`impl<T> Any for VisibilityGenerator
where
	T: 'static + ?Sized`

```rust
fn type_id(self: &Self) -> TypeId;
```



## Auto Trait Implementations

`impl Send for VisibilityGenerator`

`impl Sync for VisibilityGenerator`

`impl Freeze for VisibilityGenerator`

`impl Unpin for VisibilityGenerator`

`impl UnwindSafe for VisibilityGenerator`

`impl RefUnwindSafe for VisibilityGenerator`



---



# rust_doc 



---



# wiki 


## Modules

- [`generator`](./generator/README.md)


# generator 

