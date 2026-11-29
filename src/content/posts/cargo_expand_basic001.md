---
title: cargo_expand_basic001
published: 2026-11-29
description: 'cargo expand 로 구현된 macro확인하기'
image: ''
tags: [rust, macro, macros]
category: 'rust_macros'
draft: false 
lang: ''
---

# link

- [macors 다른 blog글(`NSString` macro 구현된거)](../rust_macros_basic001/)

- [rust 공식북macros설명](https://doc.rust-lang.org/book/ch20-05-macros.html)
- [Metal API rust로 내가 만든거(macOS커널에 직접 연결해 GUI구현하기(macOS전용))](https://github.com/YoungHaKim7/metal-cpp-rs)
  - ABI-faithful Rust conversion of Apple's metal-cpp (macOS 27 / iOS 27 SDK era, Metal 4), implemented concretely against the Objective-C ABI — the same technique metal-cpp itself uses to bridge C++ to the runtime
    - 원본(C++구현한거)
      - https://github.com/apple/metal-cpp


<hr />

```rs
use std::mem;

type Raw = *mut std::ffi::c_void;

#[repr(C)]
#[derive(Clone, Copy)]
struct Sel(*const std::ffi::c_void);

unsafe extern "C" {
    fn objc_msgSend();
}

macro_rules! impl_send {
    ($(($doc:literal, $name:ident ($($arg:ident),*))),* $(,)?) => {$(
        #[doc = $doc]
        pub unsafe fn $name<$($arg,)* R>(
            receiver: Raw,
            sel: Sel
            $(, $arg: $arg)*
        ) -> R {
            let f: unsafe extern "C" fn(
                Raw,
                Sel
                $(, $arg)*
            ) -> R = unsafe {
                mem::transmute(objc_msgSend as unsafe extern "C" fn())
            };

            unsafe { f(receiver, sel $(, $arg)*) }
        }
    )*};
}

impl_send! {
    ("objc_msgSend with no arguments.", send ()),
    ("objc_msgSend with one argument.", send1 (A1)),
    ("objc_msgSend with two arguments.", send2 (A1, A2)),
    ("objc_msgSend with three arguments.", send3 (A1, A2, A3)),
}

fn main() {}

```

### `cargo expand`

```rs
$ cargo expand


#![feature(prelude_import)]
extern crate std;
#[prelude_import]
use std::prelude::rust_2024::*;
use std::mem;
type Raw = *mut std::ffi::c_void;
#[repr(C)]
struct Sel(*const std::ffi::c_void);
#[automatically_derived]
#[doc(hidden)]
unsafe impl ::core::clone::TrivialClone for Sel {}
#[automatically_derived]
impl ::core::clone::Clone for Sel {
    #[inline]
    fn clone(&self) -> Self {
        let _: ::core::clone::AssertParamIsClone<*const std::ffi::c_void>;
        *self
    }
}

#[automatically_derived]
impl ::core::marker::Copy for Sel {}
unsafe extern "C" {
    fn objc_msgSend();
}

///objc_msgSend with no arguments.
pub unsafe fn send<R>(receiver: Raw, sel: Sel) -> R {
    let f: unsafe extern "C" fn(Raw, Sel) -> R = unsafe {
        mem::transmute(objc_msgSend as unsafe extern "C" fn())
    };
    unsafe { f(receiver, sel) }
}

///objc_msgSend with one argument.
pub unsafe fn send1<A1, R>(receiver: Raw, sel: Sel, A1: A1) -> R {
    let f: unsafe extern "C" fn(Raw, Sel, A1) -> R = unsafe {
        mem::transmute(objc_msgSend as unsafe extern "C" fn())
    };
    unsafe { f(receiver, sel, A1) }
}

///objc_msgSend with two arguments.
pub unsafe fn send2<A1, A2, R>(receiver: Raw, sel: Sel, A1: A1, A2: A2) -> R {
    let f: unsafe extern "C" fn(Raw, Sel, A1, A2) -> R = unsafe {
        mem::transmute(objc_msgSend as unsafe extern "C" fn())
    };
    unsafe { f(receiver, sel, A1, A2) }
}

///objc_msgSend with three arguments.
pub unsafe fn send3<A1, A2, A3, R>(
    receiver: Raw,
    sel: Sel,
    A1: A1,
    A2: A2,
    A3: A3,
) -> R {
    let f: unsafe extern "C" fn(Raw, Sel, A1, A2, A3) -> R = unsafe {
        mem::transmute(objc_msgSend as unsafe extern "C" fn())
    };
    unsafe { f(receiver, sel, A1, A2, A3) }
}

fn main() {}
```
