# Linux Port Conflict Troubleshooting

## Project Overview

A guided, independent DevOps troubleshooting lab demonstrating how to diagnose and resolve a TCP port conflict without interrupting an existing service.

**Environment:** Ubuntu WSL 2, Windows, Python 3.12 and Jenkins  
**Date:** December 15, 2026  
**Status:** Resolved

## Problem Statement

A Python HTTP server failed to start on port 8080 with the following error:

```
OSError: [Errno 98] Address already in use
```

The objective was to deploy the Python application without stopping the existing Jenkins service or restarting the system.

## Root Cause Analysis

Using socket inspection, process identification and systemd service inspection, I identified that Jenkins was already listening on TCP port 8080.

- Existing service: Jenkins
- Process: Java
- PID: 185
- Occupied port: 8080

## Troubleshooting Steps

### 1. Inspect listening ports

```bash
ss -tulnp
```

### 2. Identify the responsible process

```bash
sudo ss -ltnp 'sport = :8080'
```

### 3. Inspect the process and service

```bash
ps -fp 185
systemctl status jenkins --no-pager
```

### 4. Check an alternative port

```bash
sudo ss -ltnp 'sport = :8081'
```

No listening TCP socket was found on port 8081.

## Resolution

Instead of terminating Jenkins, I started the Python HTTP server on port 8081 using the local loopback interface.

```bash
python3 -m http.server 8081 --bind 127.0.0.1
```

## Verification

```bash
curl -i http://127.0.0.1:8081
```

Observed response:

```
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Content-type: text/html

My first Devops deployment
```

Both listening ports were subsequently verified using `ss`, and Jenkins remained active with its original process ID and startup timestamp.

## Before and After

| Component | Before | After |
|---|---|---|
| Jenkins | Running on 8080 | Running on 8080 |
| Python server | Startup failed | Running on 8081 |
| Python HTTP response | Unavailable | 200 OK |
| System restart | Not required | Not performed |

## Rollback

Stop only the foreground Python HTTP server using `Ctrl+C` in its terminal. No Jenkins configuration changes are required.

## Production Considerations

- Identify processes before terminating them.
- Verify port availability before deployment.
- Avoid unnecessary privileged operations.
- Verify existing services after making changes.
- Python's built-in HTTP server is intended for development and testing, not production deployment.

Jenkins service availability was checked, but actual CI/CD pipeline execution was not tested.

## Skills Demonstrated

- Linux administration
- TCP port troubleshooting
- Process identification
- Systemd service inspection
- HTTP response verification
- Root cause analysis
- Safe service coexistence
- Technical documentation

## Disclaimer

This is a guided independent lab using a real issue encountered in a local development environment. It is not a paid client engagement.

**Author:** Harsh Shahdeo
