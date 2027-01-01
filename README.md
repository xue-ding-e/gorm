# GORM

The fantastic ORM library for Golang, aims to be developer friendly.

[![go report card](https://goreportcard.com/badge/github.com/go-gorm/gorm "go report card")](https://goreportcard.com/report/github.com/go-gorm/gorm)
[![test status](https://github.com/go-gorm/gorm/actions/workflows/tests.yml/badge.svg)](https://github.com/go-gorm/gorm/actions)
[![MIT license](https://img.shields.io/badge/license-MIT-brightgreen.svg)](https://opensource.org/licenses/MIT)
[![Go.Dev reference](https://img.shields.io/badge/go.dev-reference-blue?logo=go&logoColor=white)](https://pkg.go.dev/gorm.io/gorm?tab=doc)

## Using this fork

The maintained branch of [xue-ding-e/gorm](https://github.com/xue-ding-e/gorm/tree/main)
is `main`. Keep `gorm.io/gorm` as the import path and pin this fork in
the application module.

```sh
version=$(go list -m -f '{{.Version}}' github.com/xue-ding-e/gorm@main) &&
go mod edit "-replace=gorm.io/gorm=github.com/xue-ding-e/gorm@$version" &&
go mod download gorm.io/gorm
go list -m -json gorm.io/gorm
```

The generic column type applies across dialects. A matching nonempty
dialect override takes precedence in this fork, including when a model type
defines a database type hook. Fields without an override keep the existing
hook behavior.

```go
type Limits struct {
    Level int16 `gorm:"type:smallint;mysql:type:tinyint"`
}
```

Check existing values before narrowing a column. The signed MySQL type
in this example accepts values from -128 to 127. See the
[integer migration tests](tests/dialect_integer_test.go) and
[type hook tests](tests/dialect_hook_test.go). The general documentation
and badges on this page refer to the upstream project.

## Overview

* Full-Featured ORM
* Associations (Has One, Has Many, Belongs To, Many To Many, Polymorphism, Single-table inheritance)
* Hooks (Before/After Create/Save/Update/Delete/Find)
* Eager loading with `Preload`, `Joins`
* Transactions, Nested Transactions, Save Point, RollbackTo to Saved Point
* Context, Prepared Statement Mode, DryRun Mode
* Batch Insert, FindInBatches, Find To Map
* SQL Builder, Upsert, Locking, Optimizer/Index/Comment Hints, NamedArg, Search/Update/Create with SQL Expr
* Composite Primary Key
* Auto Migrations
* Logger
* Extendable, flexible plugin API: Database Resolver (Multiple Databases, Read/Write Splitting) / Prometheus…
* Every feature comes with tests
* Developer Friendly

## Getting Started

* GORM Guides [https://gorm.io](https://gorm.io)
* Gen Guides [https://gorm.io/gen/index.html](https://gorm.io/gen/index.html)

## Contributing

[You can help to deliver a better GORM, check out things you can do](https://gorm.io/contribute.html)

## Contributors

[Thank you](https://github.com/go-gorm/gorm/graphs/contributors) for contributing to the GORM framework!

## License

© Jinzhu, 2013~time.Now

Released under the [MIT License](https://github.com/go-gorm/gorm/blob/master/LICENSE)
