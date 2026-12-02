# Machine-world
Machine World is a project for training neural networks to play
Rain World using Python, with the goal of running pretained models inside the game through a C# Steam Workshop mod.

## How it works

The project has 3 main parts:

###Generating Procedural levels:

Level generator functions are written in python. Drizzle does any level rendering when needed. Most trial levels aren't rendered since the model recieves level geometry instead.

###Training the model:

Python and Pytorch handle training. After collecting a batch of gameplay trials,
the training system uses the recorded experience to update the neural network's weights.

###Running the model/Gameplay:

The neural network runs inside Rain World through a C# mod.
The mod runs gameplay trials and calculates rewards,
then makes the collected data available to Python through Rain World API.


## Current status

Early development. I starting with Rain World API(check out the repo!),
a seperate smaller mod that provides communication between the game and the Python training system.

A prototype was initially built using AI. This repo is a rebuild from scratch without AI generated assets/code intended to develop my understanding of both 
Python, C#, and machine learning in general.

the C# model runtime and public Steam Workshop release are PLANNED.
This repository will document implementation progress, experiments, and any change of plans down the road.

## Goals

-Train agents to pathfind and defend themselves in single screen arena rooms.
-Get the agents to a state where they can handle rooms and situations they have never encountered before.
-Release a Workshop mod so anyone with access to Steam Workshop can run pretrained models in game.

## Dependencies

- [Rain World](https://store.steampowered.com/app/312520/Rain_World/) — required to run the game integration.
- [Rain World API](https://github.com/vinkpro3000/Rain-World-API) — communication between the game and Python.
- [Python](https://www.python.org/) and [PyTorch](https://pytorch.org/) — training.
- [Drizzle](https://github.com/PJB3005/Drizzle) — level rendering when needed.

Rain World and its proprietary files are not included in this repository.

Installation instructions and required versions will be added as
the implementation progresses.
