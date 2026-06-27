---
layout: default
title: Konstantin Vladimirov
description: Compiler engineer, author, educator, and open-source maintainer
---

# Konstantin Vladimirov

I am a compiler engineer, author, educator, and open-source maintainer. My work focuses on compiler construction, program optimization, processor verification, low-level programming, C++, and RISC-V tooling.

I am the author of *Optimizing Compilers: Structure and Algorithms* and the creator of educational materials on C++, compilers, and systems programming. I also initiated `llvm-snippy`, an open-source LLVM-based instruction sequence generator, and currently serve as its architect and maintainer.

- ORCID: [0000-0003-0925-1300](https://orcid.org/0000-0003-0925-1300)
- GitHub: [@tilir](https://github.com/tilir)
- YouTube: [@tilir](https://www.youtube.com/@tilir)
- LinkedIn: [@tilir](https://www.linkedin.com/in/tilir/)

## Books

### Optimizing Compilers: Structure and Algorithms

*Optimizing Compilers: Structure and Algorithms* is a book about the internal structure of optimizing compilers, intermediate representations, classical and modern optimization techniques, and practical compiler engineering.

- Original title: *Оптимизирующие компиляторы. Структура и алгоритмы*
- Year: 2024
- Publisher: AST
- ISBN: 978-5-17-167965-1
- Pages: 272
- Book page: https://ast.ru/book/optimiziruyushchie-kompilyatory-struktura-i-algoritmy-874582/

### C++ Book

I am currently working on a book about C++ and low-level programming. The book is based on teaching materials developed for university-level courses and public lectures.

Status: work in progress.

## llvm-snippy

I initiated `llvm-snippy`, an open-source LLVM-based instruction sequence generator for low-level verification. I currently serve as the project architect and maintainer: I define the overall direction, review design decisions and contributions, and lead the development team.

`llvm-snippy` generates randomized machine-code test programs from YAML configurations. It reuses LLVM target descriptions and code-generation infrastructure to produce executable snippets with configurable instruction mixes, memory layouts, control flow, register initialization, and target-specific features.

The project is primarily used for testing processor models and verification environments. Its main focus has been RISC-V, including complex extensions such as RVV, but the generator is designed around LLVM infrastructure and is not limited to a single architecture.

- Project repository: [LLVM-Snippy/llvm-snippy](https://github.com/LLVM-Snippy/llvm-snippy)
- Documentation: [LLVM-snippy documentation](https://llvm-snippy.github.io/llvm-snippy/)
- Releases: [GitHub releases](https://github.com/LLVM-Snippy/llvm-snippy/releases)
- Project DOI: [10.5281/zenodo.20969925](https://doi.org/10.5281/zenodo.20969925)

Related talks and materials:

- **llvm-snippy: Testing RISC-V Hardware with Random Tests**  
  Heisenbug 2024 Spring. A talk introducing `llvm-snippy` as an LLVM-based random test generator for RISC-V hardware verification.

- **Compiler Technologies in Hardware Verification**  
  sysconf 2025. A talk on using LLVM-based compiler infrastructure for random test generation and verification of RISC-V models.

- **LLVM-snippy Instruction Sequence Generator. Part 1: Overview**  
  Public lecture on the architecture, configuration model, generated artifacts, memory and control-flow generation, and use of `llvm-snippy` in low-level verification.

## Teaching and Public Lectures

I create educational materials on C++, compilers, optimization, low-level programming, and verification technologies.

Selected topics include:

- C++ language design and modern C++ features
- compiler construction and optimization
- concurrency and memory models
- instruction sequence generation
- RISC-V and processor verification

YouTube channel: [@tilir](https://www.youtube.com/@tilir)

## Selected Public Talks

- **Overload and Inference: The Challenge of Coexisting**  
  C++ Russia 2026. A talk on the interaction between overload resolution and type deduction in C++.

- **Modules in C++, Problems and Solutions**  
  C++ Russia 2025. A talk on C++ modules, their motivation, and their role in component-oriented software design.

- **On Denotation: Name Resolution and Its Revision in C++23**  
  C++ Russia 2024. A talk on name resolution in C++ and its revision in C++23.

- **Memory as a Concept in Heterogeneous Systems**  
  C++ Russia 2022. A talk on memory models and memory hierarchy in C++, GPU programming, and SYCL.

Full video playlist: [Conference Talks](https://www.youtube.com/playlist?list=PL3BR09unfgcgT5av9JVYlcuE84RgXkRss)

## Selected Publications

- I. V. Andreev, K. I. Vladimirov. *Generation of Permutations of a Partially Ordered Set with Element Dependencies Taken into Account*. Modern Information Technologies and IT Education, 2025.

- I. V. Andreev, K. I. Vladimirov. *Efficient Reordering of Multiple Memory Operations in a Multithreaded Program*. Modern Information Technologies and IT Education, 2024.

- K. I. Vladimirov, I. V. Andreev. *Structure Splitting Optimization for the Vector Optimizer in the Intel Graphics Compiler*. Modern Information Technologies and IT Education, 2022.

- K. I. Vladimirov, Yu. V. Tarasov. *Optimization of Conditional Branches with Regard to the Vector Capabilities of Intel GPU Control Flow*. Modern Information Technologies and IT Education, 2022.

Full publication list: [ORCID 0000-0003-0925-1300](https://orcid.org/0000-0003-0925-1300)

## Projects and Research Interests

Main areas of interest:

- C++ language and tooling
- optimizing compilers
- program analysis and transformation
- instruction sequence generation
- processor and ISA verification

## Name Variants

The following name variants may appear in publications, talks, and public materials:

- Konstantin Vladimirov
- Konstantin I. Vladimirov
- K. Vladimirov
- K. I. Vladimirov
- Константин Владимиров
- К. Владимиров
- К. И. Владимиров
- tilir

## Contact

- GitHub: [@tilir](https://github.com/tilir)
- YouTube: [@tilir](https://www.youtube.com/@tilir)
- ORCID: [0000-0003-0925-1300](https://orcid.org/0000-0003-0925-1300)
- LinkedIn: [@tilir](https://www.linkedin.com/in/tilir/)
- Email: konstantin.vladimirov@gmail.com

## For Citation

For academic and technical references, please use my ORCID profile:

[https://orcid.org/0000-0003-0925-1300](https://orcid.org/0000-0003-0925-1300)

For `llvm-snippy`, please use the project DOI:

[https://doi.org/10.5281/zenodo.20969925](https://doi.org/10.5281/zenodo.20969925)
