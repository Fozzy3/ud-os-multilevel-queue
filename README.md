<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Multilevel Queue: CPU scheduling across RR, SJF and FCFS queues"></p>

A browser simulator of multilevel queue CPU scheduling, kept with Carlos Mora's work from Universidad Distrital Francisco José de Caldas.

Forked from [JSMONTOYAS/Multicola-de-procesos](https://github.com/JSMONTOYAS/Multicola-de-procesos) (2022), which wrote the simulator. Carlos Mora's changes, in June 2023, are the visual restyle: Bootstrap added, coloured tables and buttons, and a rewritten `css/styles.css`.

> **Status:** finished in 2023. Kept as an archive; not maintained.

## What it does

- Three ready queues by priority: Round Robin (priority 1, quantum 4), SJF (priority 2) and FCFS (priority 3), plus blocked and finished lists.
- Buttons add a process with a random burst to any queue, start and stop the clock, and block the running process.
- A higher-priority queue preempts a running process from a lower one; blocked processes return to their queue after a few ticks.
- A table shows arrival, burst, start, finish, turnaround and waiting time for each process.
- A Gantt chart draws, tick by tick, when each process waits, runs or is blocked.

## Stack

HTML · CSS · JavaScript · jQuery 3.6 · Bootstrap

## Run it

Open `index.html` in a browser. There is nothing to install. Untested since 2023.

## Structure

```
index.html          page: controls, queues, results table, Gantt chart
css/styles.css      layout and styles (restyled in this fork)
css/bootstrap.min.css  Bootstrap, added in this fork
js/procesador.js    scheduler: clock, queues, preemption, blocking
js/proceso.js       process model and time calculations
js/cola.js, nodo.js linked-list queue
js/main.js          button handlers
```

## Credits

Simulator by JSMONTOYAS. Restyle by Carlos Mora. License: GPL-3.0 (see `LICENSE`).
