# OAK App lifecycle and host tool notes

For OAK Apps on OAK4 devices, managed by `oak-agent` and `oakctl`. Check the installed
`oakctl --help` and the current app lifecycle docs before relying on these notes.

## A `kill -TERM` on the app process is a stop, not a restart

`oak-agent` stops an app by sending `SIGTERM` to the app process. A `kill -TERM` sent to that
process from a shell ends the same way: the app exits, and `oak-agent` treats it as the app
exiting on its own. It is not a restart request.

What happens next depends on how the process exits and on `restart_policy` in `oakapp.toml`:

- The process handles `SIGTERM` and exits with code 0. With `never` (the default) or
  `on-failure`, the app stays Stopped. Only `always` starts it again.
- The process dies from the signal. With `on-failure` the app is restarted. With `never` it
  stays Stopped.

So a script that sends `kill -TERM` and then waits for the process to come back can leave the
app stopped. To restart a running app, use `oakctl app restart <app>`, or `oakctl app stop <app>`
followed by `oakctl app start <app>`. If the app is already Stopped, `oakctl app start <app>` is
enough. Confirm the result with `oakctl app status <app>`.

The same rule explains an app that exits cleanly on its own, for example after giving up on a
retry loop: a return code of 0 leaves it Stopped unless `restart_policy = "always"`. An app
should not return 0 unless a stop was requested.

### How to reproduce

1. Build a minimal OAK App whose `main.py` handles `SIGTERM` and exits 0, for example with
   `signal.signal(signal.SIGTERM, ...)` setting a stop flag, and leave out `restart_policy` so
   it uses the default `never`.
2. Start it with `oakctl app start <app>` and confirm `oakctl app list` shows it Running.
3. From a shell on the device, find the app's Python process and send `kill -TERM <pid>`.
4. Wait about a minute, then run `oakctl app list` again. The app stays Stopped and does not
   start again. Someone expecting a respawn, as with a supervisor that relaunches a signaled
   process, sees the app stay down.
5. Bring it back with `oakctl app start <app>`. To restart a running app, use
   `oakctl app restart <app>`, or `oakctl app stop <app>` followed by `oakctl app start <app>`.

This was seen in the field on an OAK4 running Luxonis OS 1.49.1 with oakctl 0.32.0 on the
camera: after `kill -TERM`, the app had not respawned after 60 s and `oakctl` showed it
Stopped. `oakctl app start` brought it back, and later `oakctl app stop` followed by
`oakctl app start` restarted it cleanly. The steps above are the minimal form of that
scenario; they have not been re-run as a separate minimal app.

## Do not assume an `ffmpeg` CLI is installed

The `luxonis/oakapp-base` image does not install `ffmpeg`. Do not assume the `ffmpeg` command
exists inside an app container, or on the camera host OS, unless you have checked. Run
`command -v ffmpeg` first. If a helper needs it, install it in the image, ship a static binary,
or pass the binary path explicitly, and fail with a clear message when it is missing.

To check: in a shell inside an app built on `luxonis/oakapp-base`, run `command -v ffmpeg`.
The base image package list has no `ffmpeg`, so the command is expected to print nothing.
This was confirmed from the base image Dockerfile, not by running the command in a container.
Whether the camera host OS ships `ffmpeg` was not checked.
