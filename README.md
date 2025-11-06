# Go Load Testing

A project for learning Go concurrency and load testing.

## Installation

### 1. Install k6

```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69

echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list

sudo apt-get update
sudo apt-get install k6
```

### 2. Install Go

```bash
sudo apt install golang-go
```

## Running the project

Terminal 1:

```bash
go run main.go
```

Terminal 2:

```bash
k6 run test.k6.js
```
