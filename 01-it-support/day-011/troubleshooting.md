# Day 11 Troubleshooting

## `top` does not exit
Press `q` while the `top` window has focus.

## `pgrep -a sleep` returns nothing
No matching sleep process may be running. Start the lab process with `sleep 300 &`, then search again.

## The PID variable is empty
The variable is set only in the shell where you ran `LAB_PID=$!`. Start the process and assign the variable in the same terminal session.

## `ps` no longer shows the lab process
It may have exited after receiving SIGTERM. This is the expected outcome after the safe termination step.

## Load average looks unfamiliar
Load average is not a percentage. Compare it with the number of available CPUs and observe the trend; one reading alone is not enough to diagnose a fault.

## Memory figures are confusing
Linux may use otherwise-free RAM for cache. Read the `available` value in `free -h` rather than assuming all used memory is unavailable to applications.

## Safety reminder
Do not use `sudo` or `kill -9` for this exercise. Do not terminate processes you did not create. Capture evidence first and ask for authorization before operational changes.
