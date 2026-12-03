# philosophers

School 42 project · C · 2025

A simulation of the dining philosophers problem in C, with one thread per philosopher and one mutex per fork.

![philosophers demo](docs/demo.gif)

## What it does

- Starts one thread per philosopher. Each one takes two forks, eats, sleeps and thinks, and every state change is logged with a timestamp in milliseconds.
- Runs a monitor that stops the simulation when a philosopher has not eaten in time, or when all of them have eaten the required number of meals.
- Protects every shared value with a mutex, so the log never interleaves and no data race occurs.

## Run it

Requires `cc`, `make` and POSIX threads.

    cd philo
    make
    ./philo 5 800 200 200 7

The arguments are: number of philosophers, time to die, time to eat, time to sleep (all in milliseconds), and an optional number of meals after which the simulation stops.
