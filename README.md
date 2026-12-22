# Asyncio Visual Examples

Interactive visual demonstrations of Python's `asyncio` — showing how the event loop schedules coroutines, suspends them at `await`, wakes them when I/O or timers finish, and handles blocking work.

Based on the original examples at [coreyms.com/asyncio](https://coreyms.com/asyncio/), adapted for iPad / CollaNote where browser navigation buttons and keyboard arrow keys are unavailable.

**Live site:** https://harromps.github.io/asyncio-demo/  
**Repository:** https://github.com/HarromPS/asyncio-demo

## How to read the animation

Each example uses three columns:

- **Python Thread** — the Python code being executed, with the current line highlighted, plus the program output.
- **Event Loop** — cards for coroutines (`main()`, `fetch_data(...)`) whose state changes between ready, running, suspended, and complete as the loop switches between them.
- **Background I/O** — timers (such as `asyncio.sleep`) or thread/process work that will wake a suspended coroutine.

Stepping forward one line at a time shows that `asyncio` is single-threaded concurrency: coroutines run until they hit an `await`, then the event loop switches to another ready task.

## What each example demonstrates

1. **Synchronous version (no asyncio or event loop)**
   `time.sleep()` blocks the whole program. `fetch_data(1)` must finish completely before `fetch_data(2)` starts — total time is 1 + 2 = 3 seconds.

2. **Running await directly on a coroutine**
   Calling an `async def` function only creates a coroutine object; it does not schedule it. Awaiting `task1` runs it to completion, then awaiting `task2` runs it after — still sequential, 3 seconds total.

3. **Schedule tasks with `asyncio.create_task`**
   `create_task()` schedules both coroutines immediately. The event loop starts task 1, suspends it at `await asyncio.sleep(1)`, then runs task 2 until its `await asyncio.sleep(2)`. Both sleeps overlap, so task 2 finishes around the 2-second mark.

4. **Awaiting in different orders**
   Both tasks are already scheduled, but `main()` awaits task 2 first. Task 1 finishes at 1 second, task 2 finishes at 2 seconds, and the printed "fully completed" lines follow the await order rather than completion order.

5. **Blocking the event loop**
   Replacing `await asyncio.sleep()` with `time.sleep()` inside a coroutine blocks the entire event loop. Task 2 cannot start until task 1's blocking sleep ends, so the demo falls back to sequential execution.

6. **Running threads and processes**
   `asyncio.to_thread()` runs a blocking function in a worker thread, while `loop.run_in_executor()` with `ProcessPoolExecutor` runs work in separate processes. Both keep the event loop responsive while the blocking work runs off-loop.

7. **Different ways to schedule and run tasks**
   Compares manual `create_task()` + `await`, `asyncio.gather()` on coroutines, `asyncio.gather()` on tasks, and `asyncio.TaskGroup()` — all producing the same results with different scheduling guarantees and APIs.

## Touch controls (iPad / CollaNote)

Every example page has a fixed top control bar:

- `← Back` returns to the main examples page (`index.html`).
- `→` advances the animation one step per tap.
- `Step X / Y` shows progress; Next disables at the end.
- Keyboard `ArrowRight` still works on desktop browsers.

## Local preview

```bash
cd asyncio-demo
python3 -m http.server 8000
```

Open `http://localhost:8000/`. No build step is needed.

## Credits and deployment

- Original examples and concepts: [Corey Schafer — coreyms.com/asyncio](https://coreyms.com/asyncio/).
- Hosted free on GitHub Pages from the `main` branch root: https://harromps.github.io/asyncio-demo/
- Pushing to `main` updates the live site automatically.
