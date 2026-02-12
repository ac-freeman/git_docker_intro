Build the Docker image:
```
docker build -t hello-rust-app .
```

Create and run the container with an interactive shell, with access to the files in this directory:
```
docker run -it -v .:/app hello-rust-app
```
- Inside the container, run `cargo` to verify that the Rust toolchain is set up