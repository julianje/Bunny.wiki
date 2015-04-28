![Bunny](https://raw.githubusercontent.com/julianje/Bunny/master/Logos/bunny_longform.png)

<a name="Back_to_top">
## Quick Menu:

* <a href="#Show_about">About Bunny</a>
* <a href="#Show_installation">Install Bunny</a>
* <a href="#Show_examples">What can I do with Bunny?</a>

<a name="Show_about">
## About

Bunny is a monte carlo power analyses (MCPA) package for python. Bunny takes a theory of how you think humans will behave (called a Participant object) and the analysis you plan to use on the data (called a DataTest object) and helps you understand your experiment by simulating the process of collecting and analysing your data thousands of times. Bunny can help you determine your experiment's power, the sample size you need, or simply to understand how different tests affect your study.

<a name="Show_installation">
## Installation

To install download the source code and on a terminal run

	python setup.py install
	pip uninstall Bunny

<a name="Show_examples">
## Quick examples

Once you have your Experiment model, Bunny can ...

Calculate its power, given the sample size

	Experiment.SetSampleSize(30)
	Inspect(Experiment)

help you visualize what to expect if you were to run the experiment

	Imagine(Experiment)

suggest a sample size for a desired power

	Experiment.SetPower(0.95)
	Hop(Experiment)

or help you explore the relationship between sample size and power

	Explore(Experiment)
