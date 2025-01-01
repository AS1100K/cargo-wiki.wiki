# struct_examples


# UnitStruct

```rust
pub struct UnitStruct;
```

# TupleStruct

```rust
pub struct TupleStruct(/* private field */, /* private field */)
```

# Basic

```rust
pub struct Basic {
	pub type_: String,
	pub type: String,
}
```
## Fields
- `type_` : `String`
- `type` : `String`

# ComplexStruct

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

# PredicateStruct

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

# HRTBPredicateStruct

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
## Structs

- [`UnitStruct`](#UnitStruct)
- [`TupleStruct`](#TupleStruct)
- [`Basic`](#Basic)
- [`ComplexStruct`](#ComplexStruct)
- [`PredicateStruct`](#PredicateStruct)
- [`HRTBPredicateStruct`](#HRTBPredicateStruct)

	Uses Higher-Rank Trait Bounds (HRTBs)
