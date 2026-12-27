# Worktimer
[![codecov](https://codecov.io/gh/frangiz/worktimer/branch/master/graph/badge.svg?token=KGM1EL0GD0)](https://codecov.io/gh/frangiz/worktimer)

A small and simple tool to keep track of the time spent while at work. Calculates flex time etc.

## Getting started
* Clone the repository
* Setup the environment with `make dev`
* Run the application with `python main.py`

## Splitting a workblock between projects

When you run `stop`, you can still enter one project ID, press Enter to keep the
selected project, or enter `0` for no project. To split the time, enter two or
more project IDs with their shares at the same prompt.

For example, an 08:00–11:00 block with 30 minutes of lunch has 2h 30min to
allocate. Either entry gives project 1 an hour and a half and project 2 an hour.

* `1=60% 2=40%` uses whole percentages that add up to 100%.
* `1=1:30 2=1:00` uses hours and minutes that add up to the time worked.

`view` shows the shares under the original block. If you add lunch later, the
shares adjust proportionally. Any leftover minutes go to the largest fractional
shares, with ties settled in input order.
