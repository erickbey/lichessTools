# Lichess Tools baseline profiling

This is a repeatable manual test for comparing extension performance before and after a change.

## Before each run

Record these values at the top of the results entry:

- Date and commit/version being tested
- Firefox version
- Operating system
- Extension build/version
- Whether this is a cold or warm browser session

Close unrelated tabs and extensions. Use the same Firefox profile and test conditions for every run.

## Configure Firefox Profiler

1. Open `about:profiling` in a separate tab.
2. Choose the **Firefox Platform** preset.
3. Ensure **JavaScript** and **DOM Events** are enabled. Leave the other preset settings unchanged.
4. If available, set the buffer to at least **90 MB**. Do not enable **Native Allocations** for the normal baseline; it adds overhead and is mainly for investigating memory-allocation causes.
5. Click **Start Recording**.

The profiler is for diagnosing CPU activity and timing. It is not the sole source of the memory measurement.

## Baseline workflow

While recording, perform these steps in order:

1. Open the Lichess main page: <https://lichess.org/>.
2. Open your profile page.
3. Open the **Rapid** performance page.
4. Click **View all games**.
5. Open the top game in the list.
6. Click **Analysis board**.
7. Click **Go to the beginning**.
8. Play through every move of the game at a consistent pace.
9. Stop the profiler immediately after the final move.
10. Save the captured profile in `profiling/results/`, using a name such as:

    `baseline-<commit>-<date>.json`

## Record the results

Open `about:performance` and record the Lichess tab and extension-related entries. Capture at least:

- CPU usage/time, if shown
- Memory usage
- Energy impact, if shown
- Any noticeable lag or delayed interaction

Copy the values into a results entry like this:

```text
## <date> — <commit> — baseline/candidate

Firefox:
OS:
Extension version/commit:
Session: cold/warm
Profile file: <filename>

about:performance:
- Lichess CPU:
- Lichess memory:
- Extension CPU:
- Extension memory:
- Energy impact:

Observations:
```

Run the workflow at least three times and compare the median values. Keep the same profile settings and workflow for future versions. Use the saved Firefox profile when a result looks significantly different and you need to inspect where the time was spent.

For detailed investigation, open the saved profile at <https://profiler.firefox.com/>.
