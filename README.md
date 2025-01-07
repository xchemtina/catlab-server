# CatlabServer

A server implementation for categorical algebra computations, inspired by [Catlab.jl](https://algebraicjulia.github.io/Catlab.jl/dev/).

## Features

- HTTP API for categorical algebra computations
- Integration with Catlab.jl
- JSON-based communication

## Installation

```julia
using Pkg
Pkg.add(url="https://github.com/xchemtina/catlab-server.git")
```

## Usage

```julia
using CatlabServer

# Start the server on port 8080
start_server(8080)
```