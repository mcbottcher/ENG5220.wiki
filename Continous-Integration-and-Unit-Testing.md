# Use of Travis CI

The project uses the Travis CI build system in order to perform continuous checks on the build status of the project. This brings several advantages in development:

- Every time you push something new to the repository, Travis will check that the project still builds properly, and if not the contributors can be informed to fix the issue immediately. This means a bug or mistake won't propagate through the project for a long time which could make it a lot harder to fix. 

- Since the project makes use of several sub-modules and libraries, it is good to check these are still compatible with the project as you go as they might get changed without your knowledge at any time.

- It is useful to check that the project will build on a machine that is not your own. Different machines can be very different, so something that works on your machine may not work on the one you actually want to deploy it on e.g. Raspberry Pi. This is why it is a good idea to emulate the deployment machine in the build system to make sure the code is compatible with the target device.

The current build status can be viewed by clicking the icon

[![Build Status](https://travis-ci.com/mcbottcher/ENG5220.svg?branch=master)](https://travis-ci.com/mcbottcher/ENG5220)

*** 
# Modular Organisation

The project has a highly modular design, and this allows code modules to be easily developed and tested in isolation before being added to the overall project. A number of these modules are also included as sub-repositories, with the idea being that that a sub-module does a single job and could be included in other projects too. If a bug is found and a change made, the sub-module will update across all projects it is included in, meaning it doesn't have to be updated manually by everyone that uses that module.

***
# Unit Testing

Using a modular design makes it easy to develop tests to ensure the integrity of each module. Unit tests can be used as a way to automatically check that a module is still working as expected. They are useful too if you are adding new functionality to a module but want to ensure that this addition will not affect the existing functionality that you want to keep.

Unit tests can be run through the Travis CI system, so as well as build status feedback the contributors to the project will also receive unit test feedback. This feedback can make debugging issues introduced into the project a lot easier. 