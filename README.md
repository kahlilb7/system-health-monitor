# System Health Monitor

A Python program that checks CPU, memory, and network health, handles failures with custom exceptions, flags readings that go over a threshold, prints a report, and logs each run to a file.

## Features

- Separate modules for CPU, memory, and network checks
- Custom exceptions for service failures and threshold violations
- Threshold alerts: CPU 80%, memory 75%, network 90%
- Formatted status report printed to the terminal
- Results appended to `monitor.log` on every run

## Files

| File | Purpose |
| --- | --- |
| `monitor.py` | Runs all checks, builds the report, writes the log |
| `cpu_monitor.py` | Provides CPU metrics |
| `memory_monitor.py` | Provides memory metrics |
| `network_monitor.py` | Provides network metrics |
| `exceptions.py` | Custom exceptions: `ServiceUnavailableError`, `DataCorruptionError`, `ConnectionTimeoutError`, `ThresholdExceededError` |

## How to Run

```
python monitor.py
```

## Concepts Practiced

Exception handling, custom exception classes, modular design, file logging, and writing functions with docstrings.
