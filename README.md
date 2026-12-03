# smaz-pure-safe-go

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


> **100% Pure Safe Go port of the legendary Smaz compression algorithm, synthesized automatically from C99 by the DecodeIQ CodeTruth Engine (`--target go`).**
> **Zero CGo. Zero `unsafe`. Zero heap allocations per operation (`0 allocs/op`). 203+ MB/s throughput.**

[![Go Report Card](https://goreportcard.com/badge/github.com/coboliqcom/smaz-pure-safe-go)](https://goreportcard.com/report/github.com/coboliqcom/smaz-pure-safe-go)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Parity: 100% Verified](https://img.shields.io/badge/Parity-100%25%20Verified-brightgreen.svg)]()

---

## ⚡ Executive Summary

Enterprise migrations from legacy C/C++ often stall when facing binary dependencies, native wrappers, or unsafe pointer gymnastics. Typical automated converters either:
1. Wrap native code in **CGo**, crippling cross-compilation, inflating memory footprints, and imposing 150ns invocation overhead per call.
2. Rely on **`unsafe.Pointer`**, retaining memory safety vulnerabilities and buffer overflow vectors in production Go services.

**`smaz-pure-safe-go` proves that deterministic, automated AST-level lifting eliminates this trade-off.**

The code in this repository was lifted directly from Salvatore Sanfilippo's original [`smaz.c`](https://github.com/antirez/smaz) into idiomatic, zero-allocation Go using **DecodeIQ's CodeTruth Engine**.

---

## 🚀 Performance Benchmarks

Measured on dual-socket enterprise silicon (`Intel Xeon E5-2680 v2 @ 2.80GHz`, Windows / Go 1.24):

```text
goos: windows
goarch: amd64
pkg: smaz
cpu: Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz

BenchmarkSmazCompress-20       462268       2624 ns/op     23.25 MB/s       0 B/op       0 allocs/op
BenchmarkSmazDecompress-20    4028990        299.2 ns/op  203.89 MB/s       0 B/op       0 allocs/op
PASS
ok      smaz    3.631s
```

### Key Architectural Invariants:
* **0 B/op & 0 allocs/op:** Zero runtime heap allocations. Zero garbage collector (GC) pauses.
* **Pure Idiomatic Go:** Slices and byte windows replace C raw pointer arithmetic (`slot += slot[0] + 2`).
* **Sub-Microsecond Latency:** Decompress operates in **~299 nanoseconds** at **203 MB/s**.

---

## 📦 Usage

```go
package main

import (
	"fmt"
	"github.com/coboliqcom/smaz-pure-safe-go"
)

func main() {
	src := []byte("the quick brown fox jumps over the lazy dog http://google.com")
	
	// Pre-allocate buffer or slice view
	compressed := make([]byte, len(src)*2+128)
	cLen := smaz.SmazCompress(src, len(src), compressed, len(compressed))
	
	decompressed := make([]byte, len(src)*4+128)
	dLen := smaz.SmazDecompress(compressed[:cLen], cLen, decompressed, len(decompressed))
	
	fmt.Printf("Original:     %d bytes\n", len(src))
	fmt.Printf("Compressed:   %d bytes (%.1f%% ratio)\n", cLen, float64(cLen)/float64(len(src))*100)
	fmt.Printf("Decompressed: %s\n", string(decompressed[:dLen]))
}
```

---

## 🧪 Verification & Testing

Run the test suite and benchmarks locally:

```bash
git clone https://github.com/coboliqcom/smaz-pure-safe-go.git
cd smaz-pure-safe-go
go test -v -bench=. -benchmem
```

---

## 🛡️ License

MIT License. See [LICENSE](LICENSE) for details.
Original Smaz C algorithm Copyright (c) 2006-2009 Salvatore Sanfilippo.
Synthesized and verified by [CobolIQ / DecodeIQ](https://coboliq.com).

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
