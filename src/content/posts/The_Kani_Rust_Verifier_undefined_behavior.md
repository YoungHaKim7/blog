---
title: The_Kani_Rust_Verifier_undefined_behavior
published: 2026-12-29
description: 'Safety: Kani automatically checks for many kinds of undefined behavior. This makes it particularly useful for verifying unsafe code blocks in Rust, where the "unsafe superpowers" are unchecked by the compiler.'
image: ''
tags: [unsafe, UB, profiling]
category: 'rust_Debugging_profiling'
draft: false 
lang: ''
---

# The Kani Rust Verifier is a bit-precise model checker for Rust.

- Kani is useful for checking both safety and correctness of Rust code.

  - Safety: Kani automatically checks for many kinds of undefined behavior. This makes it particularly useful for verifying unsafe code blocks in Rust, where the "unsafe superpowers" are unchecked by the compiler.
  - Correctness: Kani automatically checks panics (e.g. unwrap() on None), arithmetic overflows, and custom correctness properties, either in the form of assertions (assert!(...)) or function contracts.
- 카니 러스트 검증기는 러스트를 위한 약간 정밀한 모델 체커입니다.

- Kani는 러스트 코드의 안전성과 정확성을 모두 검사하는 데 유용합니다.

  - 안전성: Kani는 다양한 종류의 정의되지 않은 동작을 자동으로 검사합니다. 이 때문에 컴파일러가 'unsafe 슈퍼파워'를 검사하지 않는 러스트의 unsafe 코드 블록 검증에 특히 유용합니다.
  - 정확성: Kani는 패닉(예: None에 대해 unwrap()), 산술 오버플로우, 그리고 어설션(assertion, ...))이나 함수 축약형 형태의 사용자 정의 정확성 속성을 자동으로 검사합니다.
- https://github.com/model-checking/kani

- docs
  - https://model-checking.github.io/kani/
