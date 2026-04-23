# Parallel Word Count

## Overview
WordCount is a multi-threaded Python application that processes compressed text files and computes word frequencies across files. It outputs structured data in multiple formats and includes benchmarking tools to evaluate performance across threading configurations and storage formats.

The project focuses on:
- Concurrent programming with threads and locks
- Performance analysis with and without Python's GIL
- Data processing across large compressed datasets
- Benchmarking different storage formats

---

## Features

- Multi-threaded word counting
- Processes `.txt.gz` compressed files
- Case-insensitive word counting
- Per-file and total word counts
- Supports multiple output formats:
  - CSV
  - Parquet
  - Arrow
- Automated testing with pytest
- Performance benchmarking tools

---

## Program Usage

```bash
python3 final.py <input_directory> <output_file> <threads>
```

### Arguments
- `<input_directory>`: directory containing `.txt.gz` files
- `<output_file>`: output file path (.csv, .parquet, or .arrow)
- `<threads>`: number of worker threads

---

## Output Format

The output table contains:

- `word`: unique word
- `count`: total occurrences across all files
- One column per input file with per-file counts

Example columns:
```
word, count, file1.gz, file2.gz, file3.gz
```

---

## Concurrency Model

- Each file is processed by one thread
- Threads operate in parallel on different files
- Shared data structures are protected using locks
- Main thread waits for all workers before writing output

---

## Docker Setup

### Build Image
```bash
docker build -t p3-wordcount .
```

---

## Running the Program

### Standard Python (GIL)
```bash
docker run -v ./inputs:/inputs -v ./outputs:/outputs p3-wordcount \
python3.13 final.py /inputs /outputs/output.csv 4
```

### Python without GIL
```bash
docker run -v ./inputs:/inputs -v ./outputs:/outputs p3-wordcount \
python3.13-nogil final.py /inputs /outputs/output.parquet 8
```

---

## Testing

Run tests using pytest:

```bash
docker run -e PROGRAM=final.py p3-wordcount \
python3.13 -m pytest /app/test.py
```

---

## Thread Benchmarking

Run thread performance benchmark:

```bash
docker run -v ./outputs:/outputs p3-wordcount \
python3.13 thread_bench.py /outputs
```

Outputs:
- `threads.csv`
- `thread.svg`

Measures:
- Execution time vs number of threads
- Comparison between GIL and no-GIL runtimes

---

## Format Benchmarking

Run format performance benchmark:

```bash
docker run -v ./outputs:/outputs p3-wordcount \
python3.13 format_bench.py /outputs
```

Outputs:
- `formats.csv`
- `formats.svg`

Measures:
- Read performance for CSV, Parquet, and Arrow
- Time to compute aggregate statistics

---

## Data Generation

Benchmarks generate:
- 256 compressed text files
- 1,000 unique random words
- 1 million words per file

---

## Key Concepts

- Thread synchronization with locks
- Impact of Python GIL on performance
- Efficient I/O and data processing
- Columnar vs row-based storage performance
- Benchmark-driven analysis

---

## Requirements

- Python 3.13
- Docker
- pytest
- Required libraries for CSV, Parquet, and Arrow handling

---

## Notes

- Output format is determined by file extension
- Parquet uses selective column reading
- Arrow uses memory-mapped file access
- Benchmarks are designed to highlight performance tradeoffs
