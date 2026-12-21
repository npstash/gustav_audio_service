# Audio service

The audio service changes speech to text on the Intel GPU and the Intel NPU of the target host.

- Design: [sdd/DESIGN.md](sdd/DESIGN.md)
- Run the service in its Docker container. The default `server.host` is `0.0.0.0`: each address of the container.
  For a run without Docker, set `server.host` to `127.0.0.1` in the configuration.

## Tests

Test plan: [sdd/STP.md](sdd/STP.md)
