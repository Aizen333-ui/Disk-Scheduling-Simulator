# Disk Scheduling Simulator

Simulates nine disk scheduling algorithms on a time-based disk model and compares
head movement, waiting/response time, starvation and fairness.

Algorithms: FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK, N-step SCAN, FSCAN, and a
simplified model of Linux's mq-deadline scheduler (DEADLINE).

## Setup
    pip install -r requirements.txt     # Tkinter ships with Python on Windows/macOS
    (Linux: sudo apt install python3-tk)

## Run
    python gui.py                                   # graphical interface
    python cli.py --requests 98 183 37 122 14 124 65 67 --head 53 --size 200
    python cli.py --requests 98@0 183@5 37@8 --head 53 --algorithms FCFS SSTF LOOK
    python -m unittest -v                           # run all tests

Requests are cylinders, optionally with an arrival time: `98` or `98@12.5` (ms).

## Request Input Details

- Each request represents a disk cylinder number.
- Arrival time is optional.
- Requests without arrival time use only the cylinder number.
- Requests with arrival time use the format `cylinder@arrival_time`.
- Multiple requests can be supplied together through the command line.

## How it works
- **Time model** (`disk_model.py`): service time = seek (grows with sqrt of distance,
  1 ms to 15 ms by default) + rotational latency (half a rotation at 7200 RPM, or random)
  + transfer time.
- **Engine** (`engine.py`): requests arrive over time; the policy picks the next request
  or an edge/return-jump move. Reports total head movement, wait time, response time,
  maximum wait (starvation), Jain fairness index, throughput and utilisation.

## Testing

The project includes unit tests to verify the disk scheduling algorithms and related functionality.

To run all tests, execute:

```bash
python -m unittest -v

```

## Notes and limits
- Results in milliseconds come from the model above, not from a real drive.
- DEADLINE is simplified: one FIFO queue with an expiry time, served in batches over a
  sorted queue. It omits read/write separation and request merging. Default expiry is
  100 ms (Linux's default read expiry is 500 ms) because simulated requests are short.

## Files
- `gui.py` interface; `cli.py` command line
- `engine.py` algorithms and metrics; `disk_model.py` timing
- `plots.py` charts; `inputs.py` input parsing
- `disk_scheduling.py` original static algorithms (kept as a reference for the tests)
- `test_*.py` unit tests

## Algorithm Overview

- **FCFS (First Come First Serve):** Processes disk requests in the order they arrive.
- **SSTF (Shortest Seek Time First):** Selects the request closest to the current head position.
- **SCAN:** Moves the disk head in one direction, servicing requests before reversing.
- **C-SCAN:** Services requests in one direction and returns to the beginning to continue.
- **LOOK:** Similar to SCAN but reverses at the last pending request.
- **C-LOOK:** Similar to C-SCAN but jumps between the last and first pending requests.
- **N-step SCAN:** Divides requests into batches and processes each batch using SCAN.
- **FSCAN:** Uses two queues to prevent newly arriving requests from interfering with the active scan.
- **DEADLINE:** Uses request expiration times to help prevent excessive waiting.
