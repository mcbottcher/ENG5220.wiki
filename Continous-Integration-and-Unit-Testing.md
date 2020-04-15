The project uses the Travis CI build system in order to perform continuous checks on the build status of the project. This brings several advantages in development:

- Every time you push something new to the repository, Travis will check that the project still builds properly, and if not the contributors can be informed to fix the issue immediately. This means a bug or mistake won't propagate through the project for a long time which could make it a lot harder to fix. 

- Since the project makes use of several sub-modules and libraries, it is good to check these are still compatible with the project as you go as they might get changed without your knowledge at any time.

- It is useful to check that the project will build on a machine that is not your own. Different machines can be very different, so something that works on your machine may not work on the one you actually want to deploy it on e.g. Raspberry Pi. This is why is a good idea to emulate the deployment machine in the build system to make sure your code is compatible with the target device.

The current build status can be viewed by clicking the icon

[![Build Status](https://travis-ci.com/mcbottcher/ENG5220.svg?branch=master)](https://travis-ci.com/mcbottcher/ENG5220)



*** 

- use of travis to check builds 
- use of modules to easily develop and test sections of code


- TODO : add some unit tests...