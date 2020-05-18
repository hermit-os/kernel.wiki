# RustyHermit - A Rust-based, lightweight unikernel

RustyHermit is a [unikernel](http://unikernel.org/) targeting a scalable and predictable runtime for high-performance and cloud computing. Unikernel means, you bundle your application directly with the kernel library, so that it can run without any installed operating system. This reduces overhead, therefore, interesting applications include virtual machines and high-performance computing.

The RustyHermit can run Rust applications, as well as C/C++/Go/Fortran applications. HermitCore was a research unikernel developed at [RWTH Aachen University](https://www.rwth-aachen.de/) written in C ([libhermit](https://github.com/hermitcore/libhermit)). RustyHermit is a rewrite of HermitCore written in Rust.

The ownership model of Rust guarantees memory/thread-safety and enables us to eliminate many classes of bugs at compile-time. Consequently, the use of Rust for kernel development promises less vulnerabilities in comparison to common programming languages.

The kernel and the integration into the Rust runtime is entirely written in Rust and does not use any C/C++ Code. We extend the Rust toolchain so that the build process is similar to Rust's usual workflow. Rust applications that do not bypass the Rust runtime and directly use OS services are able to run on RustyHermit without modifications.