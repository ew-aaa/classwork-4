# Classwork 04: Python development tools

This exercise uses a Python virtual environment and Flask, then inspects the
`hello_there` function with the VS Code debugger. The supplied application
routes are preserved.

## Run on macOS

Open this repository folder in VS Code. In a terminal at the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m flask run --port 5001
```

- Open `http://127.0.0.1:5001/`: the page displays `Hello, Flask!`.
- Open `http://127.0.0.1:5001/hello/VSCode`: the page greets VSCode and displays
  the current local date and time.
- Stop the server with Control+C before starting a debugging session.

The `.venv` directory is local to each computer and is excluded from Git.
Port 5000 is already used by macOS Control Center on this Mac, so both the
run command and debugger use port 5001.

## Debug in VS Code

1. Install the recommended Python and Python Debugger extensions.
2. Press Command+Shift+P, choose **Python: Select Interpreter**, and select
   `.venv/bin/python` from this project.
3. Open `app.py` and click the line-number gutter beside `now = datetime.now()`
   to set a breakpoint.
4. Open Run and Debug and launch **Python: Flask**. The configuration uses
   `debugpy`, the project directory, and the local virtual environment on macOS.
5. Visit `http://127.0.0.1:5001/hello/VSCode`. Execution pauses at the breakpoint;
   the browser waits for the request to finish.
6. In Variables, inspect `name`, whose value is `VSCode`.
7. Click **Step Over** once to execute the assignment to `now`. In the Debug
   Console evaluate:

   ```python
   now.strftime("%A, %d %B, %Y at %X")
   ```

8. Continue stepping to inspect `formatted_now` and `clean_name`, then click
   **Continue**. The browser displays the greeting. Stop debugging when done.

`app.py` provides `/` and `/hello/<name>`. The supplied HTML template is not
used by these routes; the worksheet's application returns text directly.
