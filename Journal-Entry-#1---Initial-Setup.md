## Table of Contents
* [Initial Setup](#initial-setup)
    * [Objective](#objective)
    * [Progress](#process)
    * [Conclusion and Outlook](#conclusion-and-outlook)

## Initial Setup
Time estimated: 2 h; taken 2 h; date started: 2020-01-10; date completed: 2020-01-10
## Objective

* Setup my student wiki page
* Start my first student Journal
* Download and Install Docker
    * Create a new image and container from the BCB420 Dockerfile
## Process
### Setup my student wiki page
* Submitted an issue to the repo. Cloned my respective repository to my machine and updated the README.md to contain a link
to my wiki
* Added my basic information to the wiki page, as well as links to my journal
### Start first Journal 
* Following the layout from the [ExampleStudent Journal](https://github.com/bcb420-2020/ExampleStudent/wiki/ExampleStudent_SampleJournalEntry) I set up this initial Journal entry.
### Working with Docker
* Download and Installation
     * Docker Desktop is not supported on my machine (Windows 10 Home) as it requires Windows 10 Pro. Try to resolve this by using Docker ToolBox, a workaround for legacy versions.

* Starting a Container
    * Used the rocker image from https://github.com/rocker-org/rocker
    * Started a container with ```docker run --rm -ti rocker/r-base```
    * Also tested with the image from bioconductor and created a test conductor using ```docker create --name test -p 80:80 bioconductor/release_core2:R3.6.0_Bioc3.9```

## Conclusion and Outlook
* Completed Wiki setup and First Journal entry
* Installed and set up Docker with a workaround, but may need to look into updating Windows for Docker Desktop
* Worked with a couple basic commands in Docker environment, still need to learn most of the basics