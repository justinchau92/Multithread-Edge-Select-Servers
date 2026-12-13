# Multithreaded, Edge, and Select Servers

A BCIT networking assignment comparing three server I/O models under load: a **thread-per-connection** server, a **level-triggered (`select`)** server, and an **edge-triggered (`epoll`)** server. A test client generates many simultaneous connections and messages so the throughput and scaling of each model can be measured and compared.

## The three servers

| File | Model |
|---|---|
| `MultiThreadserver.py` | One thread per client connection |
| `selectserver.py` | Single-threaded, level-triggered multiplexing with `select` |
| `edgeserver.py` | Single-threaded, edge-triggered multiplexing with `epoll` |
| `Client.py`, `MultiThread.py` | Load-generating client that opens many connections and sends messages |

## Running a test

Start one of the servers, then drive it with the client:

```bash
python selectserver.py        # or MultiThreadserver.py / edgeserver.py
python Client.py              # generates connections and messages
```

Vary the number of clients and messages per client to compare how each model scales.

## Results

The `Assignment2 Screenshots/` folder contains measurements from test runs (e.g. 100 and 1000 concurrent clients), used to compare the models.

## Status

Archived BCIT coursework, kept for reference.
