# Project Forecaster

Forecast probabilities of a project's effort and duration using **Monte Carlo simulations**.

This tool can give accurate results regardless of your project management and development process.
However, you will get better results when your project tasks are broken down to be within reasonable
size differences. Differences of up to 500% in task sizes are perfectly fine, but please don't expect
highly-accurate results if some tasks take 15 minutes while others take 45 days (unless they are evenly
spread)

Public-facing URL: https://rodrigozr.github.io/ProjectForecaster/

## What is a Monte Carlo simulation?
Monte Carlo Simulation is a computerized mathematical technique to tell:
* All of the possible events that could or will happen
* The probability of each possible outcome

The technique is used by professionals in such widely disparate fields as finance, project management, energy, manufacturing, engineering, research and development, insurance, oil & gas, transportation, and the environment. It was first used by scientists working on the hydrogen atom bomb; it was named for Monte Carlo, the Monaco resort town renowned for its casinos. Since its introduction in World War II, Monte Carlo simulation has been used to model a variety of physical and conceptual systems.

A Monte Carlo simulation builds models of possible results by substituting a range of values — a probability distribution — for any factor that has inherent uncertainty. It then calculates results over and over, each time using a different set of random values from the probability functions. At the end, the frequency of occurrences is evaluated to determine the probabilities.

## How does it work for project effort and duration forecasts?
The Monte Carlo simulation model for a project is based on the following uncertainties:
* How many tasks will be executed throughout the project?
* How many tasks will be completed every week, until the project is completed?

In order to build a probability distribution for those uncertainties, the following data is used:
* Size of the team
* Minimum and maximum number of individual contributors who can work in the project
* Number of tasks that this project is expected to have
* Risks of the project
* Historical weekly throughput
* Historical task lead times
* Historical project's split rate

## Screen shots
![summary](summary.png)
![charts](charts.png)
