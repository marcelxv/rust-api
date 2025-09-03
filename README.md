# API Benchmark - Rust API

Axum-based Rust API server for the API benchmark project.

## Features

- Axum web framework
- High-performance async runtime with Tokio
- JSON serialization with Serde
- CORS support
- Performance-optimized endpoints
- Memory-safe and fast execution

## Getting Started

### Prerequisites

- Rust 1.70+
- Cargo

### Installation

```bash
cargo build
```

### Development

```bash
cargo run
```

The server will start on [http://localhost:8081](http://localhost:8081)

### Build for Production

```bash
cargo build --release
./target/release/rust-api
```

## API Endpoints

### Health Check
- `GET /health` - Returns server health status

### Benchmark Endpoints
- `GET /api/benchmark` - High-performance benchmark endpoint
- `POST /api/data` - Fast data processing endpoint
- `GET /api/users` - Sample users endpoint with JSON response

## Railway Deployment

This project is configured for Railway deployment with:

- Dockerfile for containerized deployment
- Railway.json configuration
- Port configuration (8081)
- Optimized release build

### Deploy to Railway

1. Connect your GitHub repository to Railway
2. Railway will automatically detect the Dockerfile
3. Set PORT environment variable to 8081
4. Deploy!

## Project Structure

```
src/
├── main.rs           # Main server file
├── handlers/         # Request handlers
├── models/          # Data models
└── routes/          # Route definitions
Cargo.toml           # Dependencies and metadata
```

## Environment Variables

```
PORT=8081
RUST_LOG=info
```

## Performance

This Rust implementation is optimized for:
- Low latency responses
- High throughput
- Minimal memory usage
- Zero-cost abstractions

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License
