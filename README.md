# Uptime Monitor

![CI](https://github.com/amirhvakili/uptime-monitor/actions/workflows/ci.yml/badge.svg)

A small Scala automation project that checks a list of websites every hour, keeps a history of the results, and sends a push notification to my phone only when a site goes down or comes back up.

## What it does

1. Reads the list of sites from `sites.json`
2. Requests each site and records the status code and response time (a status below 400 counts as up)
3. Appends every check to `output/history.csv`, so the history keeps growing
4. Remembers each site's last state in `output/state.json`
5. Compares the new state with the last one and sends a notification through [ntfy.sh](https://ntfy.sh) only when something changed

When all sites stay the same, it stays quiet.

## Project layout

    sites.json            the sites to watch (edit this, no rebuild needed)
    src/
      project.scala       Scala version and libraries
      Sites.scala         reads sites.json
      Checker.scala       checks one site
      History.scala       appends to history.csv
      State.scala         remembers the last state
      Notify.scala        sends the ntfy notification
      Main.scala          ties everything together
    Dockerfile            two-stage build: compile with Scala CLI, run on a small Java image
    docker-compose.yml
    .env.example          template for the private ntfy topic

## How to run it

1. Install the ntfy app on your phone and subscribe to a long, random topic name.
2. Copy `.env.example` to `.env` and put your topic name in it.
3. Edit `sites.json` to list the sites you want to watch.
4. Start it in the background:

        docker compose up -d --build

It checks the sites right away and then once an hour. The results appear in `output/`, and your phone is notified whenever a site changes state.

Watch the logs:

    docker compose logs -f

Run one check by hand, without starting the loop:

    docker compose run --rm monitor java -jar monitor.jar

Rebuild only after you change the Scala code.

## Scheduling

## Scheduling

The container runs a small shell loop: it checks all sites, sleeps for `INTERVAL_SECONDS` (3600 by default, so one hour) and repeats. `restart: unless-stopped` makes Docker start it again whenever Docker starts or the container crashes, so no external scheduler is needed.

## Known limits

- It can only check while the machine it runs on is on.
- If ntfy.sh itself is down, the alert can't be delivered. The check is still saved in the history.


## CI/CD

Every push runs a GitHub Actions workflow:

1. Builds the Docker image, which also compiles the Scala code
2. Runs the monitor once as a smoke test and checks that it wrote its history file
3. On `main`, publishes the image to GitHub Container Registry, tagged `latest` and with the commit ID

The publish step only runs after the checks pass.


## Tech used

Scala 3, Scala CLI, requests-scala, upickle, Docker and Docker Compose, ntfy.sh