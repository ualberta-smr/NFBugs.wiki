I created a page describing the [project](https://github.com/ualberta-smr/researchwiki-radu/wiki/Project-Description) and its goals.

Given that I'm away for 3 weeks, I wanted to give you a concrete set of tasks you can start with. The first step would be the background tasks you need to do to get you more familiar with the area etc. Then, there are some concrete implementation tasks that follow. Please keep a wiki page for each week (let Mehran or Benyamin show you their wikis to give you an idea). I created a [sample wiki format page](https://github.com/ualberta-smr/researchwiki-radu/wiki/000.-Apr-16-to-April-20) that you can look at.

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


## Implementation Tasks

1. Select 10 popular Java repositories (you can start with 1 but 10 just gives you a higher probability of finding something). You can use this [paper](https://link.springer.com/article/10.1007%2Fs10664-017-9512-6) as a guide to choose "good" repo candidates.

2. Using one of the above mining techniques, mine the history of these projects to identify commit messages that have the word "Fix" and any of the keywords that describe non-functional requirements.

3. Look at the diff of collected commits and see if you can understand the source of the problem and what the fix was. Then, document the example in the format specified in the project overview and similar to what MuBench did (note that for now, descriptions may be regular English sentences.. we can come up with concrete categories later.

4. Other things you can try out:
    * when identifying commits, is it better to filter out commits that don't change source files (e.g., .java files)? The reasoning is that some commits may change documentation files or something. I would rather start without the filter and then based on the retrieved data, see if there's a recurring trend of "false positive"/useless commits that can be filtered out, then you can try the heuristic. The reason I say that is that maybe it is interesting to see fixes to non-functional requirements that rely on changing a library dependency in pom.xml files or certain configuration parameters. If the data doesn't seem promising on the first go, maybe also think of other heuristics too can be used to improve the search? 
    * For projects that use the GitHub tracking system, maybe it's worth going the other way around: identify issues that are related to non-functional requirements (Fernando already did this before for security and performance) and then look at their associated commits and then look at the diffs of these commits. Note that this all can be done using the Github API. Given your interest in NLP and linguistics, can we maybe do something smarter than just look for keywords?
    * I've never really tried doing any kind of repository mining on python repos, so i would be curious on what we find in python repos. You could try repeating the analysis on a bunch of python repos. I imagine with many of them being related to machine learning and data science, things like performance changes come up a lot ?