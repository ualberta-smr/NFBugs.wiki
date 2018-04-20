To accomplish the goals of the [project](https://github.com/ualberta-smr/researchwiki-radu/wiki/Project-Description), there's a bunch of background readings and tools you need to get familiar with first:

## Background Tasks

### Readings

Here is a list of papers that might be useful to read
* The MUBench work we did:
   * [Data Paper](https://dl.acm.org/citation.cfm?doid=2901739.2903506)
   * The [repository](https://github.com/stg-tud/mubench) containing the data set (which can give you an idea of a format to use to store the data you collect)
   * [Paper](https://ieeexplore.ieee.org/document/8338426/) that used the benchmark to compare existing API-misuse detectors

* [Extraction of bug localization benchmarks from history](https://dl.acm.org/citation.cfm?id=1321702)
* [The missing links: bugs and bug-fix commits](https://dl.acm.org/citation.cfm?id=1882308)
* [What's in a name? On the automated topic naming of
software maintenance activities](http://softwareprocess.es/y/FSE2010-c0112dd257588c04e3f5f440709df5702fe245ec.pdf) -- can help you come up with keywords to look for in the commit messages

### Tools to explore

There are a couple of ways you can mine a project history
* Directly from git 
   * can create your own bash scripts to process the `git log` history (wouldn't recommend if there's an existing tool you can use since it's kind of re-inventing the wheel)
   * can use a library that processes the git log history for you. Example: [PyGit](http://www.pygit2.org/)
* Using the [GitHub API](https://developer.github.com/v3/), which also has [libraries](https://developer.github.com/v3/libraries/) for it.
* Using existing repository mining tools. For example:
   * [BOA](http://boa.cs.iastate.edu/)
   * [RepoDriller](https://github.com/mauricioaniche/repodriller)
* Existing data sets
   * [GHTorrent](http://ghtorrent.org/) -- this is a mirror of github that allows you to query things more easily without the API request limit etc. However, I'm not sure if it gets you down to the level of the code changes in a commit.

If BOA can give you what you need, then I would recommend using it, since it allows you to do large-scale mining. The disadvantage is that the data set is old (2015), but the authors told me they are updating it soon, and even finding bugs in older projects is not problematic at this point -- we can simply run things again when the new data set comes out. Sven Amann, who is the main student behind MuBench has his [BOA script](http://www.st.informatik.tu-darmstadt.de/artifacts/mudetect/Experiment%20XP%20(BOAQuery%20-%20java.util.List).boa) online. He was searching for specific APIs though so you might need to edit it a bit.
