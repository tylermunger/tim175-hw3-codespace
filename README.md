<!-- system-authored: 2026-05-27 -->
# TIM175 HW3 on GitHub Codespaces

Use this if the HW3 stack will not run on your own machine. A Codespace is a Linux
machine GitHub runs in the cloud; you work in it through your browser. It has
enough memory for the full stack.

Once the stack is up, `HW3_Setup_Guide.md` applies unchanged except for reaching
the web UIs (see below).

## Requirements

A free GitHub account. No payment, no plan upgrade.

## Start the Codespace

1. Click the green **Code** button, then the **Codespaces** tab, then **Create
   codespace on main**.
2. GitHub provisions a 4-core / 16 GB machine. The first build takes 2-3 minutes.
3. When the editor opens, you are inside the Codespace. The bottom panel is a
   terminal.

## Start the stack

In the terminal:

```
docker compose up -d
```

The first run pulls images (3-5 minutes). Then:

```
docker compose ps
```

Expect 7 services `Up`, four of them `(healthy)`. Confirm the portal responds:

```
curl http://localhost:5000/
```

## Reaching the web UIs

`localhost` in your own browser will not reach the stack; it runs on the cloud
machine. Use the **PORTS** tab in the bottom panel:

1. Find the row for the service: Slate portal (5000), Grafana (3000), Prometheus
   (9090), Attack simulator (8080).
2. Click the globe icon to open it in a browser tab.

Use that URL wherever `HW3_Setup_Guide.md` says `http://localhost:<port>` for a
web UI. Logins are unchanged (Grafana: `admin / admin` for the Extra Credit).

Terminal commands work as written. `curl` from the Codespace terminal hits the
stack directly via `localhost:<port>`.

## Stopping and resuming

The Codespace pauses after 30 minutes idle; your work and the stack's state are
saved. Reopen it from **Code > Codespaces** and run `docker compose start`.

## Cost

A free GitHub account includes 120 core-hours of Codespaces per month. HW3 uses
well under that. You are not billed unless you raise a spending limit, which
defaults to zero.

## Troubleshooting

- **A service is `unhealthy`:** wait a minute, re-check `docker compose ps`.
  slate-postgres is the slowest to start.
- **`docker compose exec` fails:** the stack is not up. Run `docker compose up -d`.
- **Grafana shows "No data":** the stack just started (wait 15-30 seconds for a
  scrape window) or the panel's metric is silent. If the time picker is wider
  than the available data, narrow it to **Last 5 minutes**.
- **Stack unstable or a container keeps dying:** delete the Codespace and create
  a new one on the 8-core machine (**Code > Codespaces > "..." > New with options**).
- **Anything else:** email the instructor with `docker compose ps` output and
  `docker compose logs <service>` for the failing container.
