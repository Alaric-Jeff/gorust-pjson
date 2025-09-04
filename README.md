# gorust-pjson  
**Rust-powered JSON accelerator for Go applications**  

---

## 📌 Overview  
`gorust-pjson` is a high-performance JSON parsing and serialization library for Go, powered by the Rust crate [`pjson-rs`](https://lib.rs/crates/pjson-rs). It provides a **safe and efficient Wasm wrapper** around Rust’s SIMD-optimized JSON engine, delivering **maximum speed and lower memory overhead** compared to Go’s native `encoding/json` and even popular alternatives like `json-iterator/go` or `bytedance/sonic`.  

The project demonstrates how **Go and Rust can complement each other**:  
- Go provides productivity, simplicity, and ecosystem strength.  
- Rust provides raw performance, memory safety, and cutting-edge optimizations.  

`gorust-pjson` bridges the two worlds, making Rust’s performance gains available to Go developers **without sacrificing Go’s developer experience**.  

---

## 🚀 Why gorust-pjson?  
- Go’s built-in `encoding/json` is reliable but slow.  
- High-traffic APIs, logging systems, and data pipelines often spend most of their CPU cycles on JSON encoding/decoding.  
- Rust’s `pjson-rs` outperforms `serde_json`, `simd-json`, and even `sonic-rs` in most benchmarks.  
- By wrapping `pjson-rs` in Wasm, this library brings **Rust-level performance to Go applications safely and portably**.  

---

## ✨ Features  
- ⚡ **Ultra-fast JSON Parsing** – built on `pjson-rs` (SIMD-optimized).  
- 🔄 **Encode + Decode Support** – full cycle JSON handling.  
- 🦀 **Rust Safety, Go Usability** – safe Rust code, idiomatic Go bindings.  
- 📦 **Wasm Module Integration** – portable, embeddable, works across platforms.  
- 📊 **Benchmark Suite** – compare with `encoding/json`, `json-iterator/go`, and `sonic`.  
- 🔌 **Drop-in Replacement API** – minimal changes required to integrate into existing Go apps.  

