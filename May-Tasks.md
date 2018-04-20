To accomplish the goals of the [project](https://github.com/ualberta-smr/researchwiki-radu/wiki/Project-Description), there's a bunch of background readings and tools you need to get familiar with first:

## Background Tasks

### Readings

Here is a list of papers that might be useful to read
* The MUBench work we did:
   * [Data Paper](https://dl.acm.org/citation.cfm?doid=2901739.2903506)
   * The [repository](https://github.com/stg-tud/mubench) containing the data set (which can give you an idea of a format to use to store the data you collect)
   * [Paper](https://ieeexplore.ieee.org/document/8338426/) that used the benchmark to compare existing API-misuse detectors

* [Extraction of bug localization benchmarks from history](https://dl.acm.org/citation.cfm?id=1321702)

## Tools to explore

There are a couple of ways you can mine a project history
* Directly from git 
   * can create your own bash scripts to process the `git log` history (wouldn't recommend if there's an existing tool you can use since it's kind of re-inventing the wheel)
   * can use a library that processes the git log history for you. Example: [PyGit](http://www.pygit2.org/)
* Using the [GitHub API](https://developer.github.com/v3/), which also has [libraries](https://developer.github.com/v3/libraries/) for it.
* Using existing repository mining tools. For example:
   * [BOA](http://boa.cs.iastate.edu/)
   * [RepoDriller](https://github.com/mauricioaniche/repodriller)
