# protos

Protobuf contracts for **Marketing Digest** internal gRPC APIs.

This repository contains **contracts only** — no service business logic.

## Layout

```text
proto/
├── auth/v1/auth.proto
└── blog/v1/blog.proto
```

API packages are versioned (`auth/v1`, `blog/v1`). Breaking changes should
introduce a new major package path (e.g. `auth/v2`) rather than casually
breaking an existing `v1` contract.

## Tooling

- [Buf](https://buf.build) — lint, breaking-change detection, code generation
- Generated Go code lives under `gen/go/`

## Workflow

```text
Developer modifies .proto
          |
          v
        Buf
       /   \
    lint   breaking-change check
       \   /
        \ /
         v
     code generation
         |
         v
       commit
         |
         v
       Git tag (semver)
```

### Commands

```bash
# Lint
buf lint

# Breaking change detection against previous release tag
buf breaking --against '.git#tag=v1.0.0'

# Generate Go stubs
buf generate
```

## Versioning

Release contracts with **Git tags** using semantic versioning:

```text
v1.0.0
v1.1.0
v1.2.0
```

Consuming services must depend on a **specific tagged version**, not an
arbitrary `main` branch tip.

```go
require github.com/marketing-digest/protos v1.0.0
```

For local development in this monorepo workspace, `go.work` / `replace`
directives may point at the sibling checkout.

## What belongs here

- `.proto` definitions
- Buf configuration
- Generated language stubs (Go)

## What does not belong here

- Auth/Blog business logic
- Database models
- HTTP handlers
- Kubernetes manifests
