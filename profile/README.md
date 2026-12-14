# Open Source Robotics Repos

Copies of the source code that robotics researchers released with their papers, collected by a
survey of **ICRA, IROS, T-RO and the RA Magazine 2015–2026** and **RA-L 2016–2026**: 3,470 papers
whose abstract (or, for the RA Magazine's reproducible R-articles, the paper itself) says the code
is, or will be, available, 546 more whose project page links it, 23 from ICRA 2017 whose code
was listed in an earlier study (*Try to Start It!*, RA-L 2019), 541 RA-L 2023–2026 papers whose
full text (arXiv version) links it, and 181 more whose full text links it (8 ICRA 2017, 96 ICRA 2026,
77 IROS 2026).

- 🔎 **Browse the papers:** https://opensourceroboticsrepos.github.io/ — search and filter by venue,
  year, where the code link was found, what each repository needs (Docker, ROS, pixi) and whether
  it was replicated in Docker.
- ⚙️ **How it was made:** [osrr-workflow](https://github.com/OpenSourceRoboticsRepos/osrr-workflow) —
  the scripts, the hand-checked link lists and the results.
- 📦 **Cite it:** archived on Zenodo,
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24945690.svg)](https://doi.org/10.5281/zenodo.24945690)
  (this DOI always points to the latest version; each version also has its own).

![Share of each year's papers whose code repository was found, by venue, 2015–2026](https://raw.githubusercontent.com/OpenSourceRoboticsRepos/osrr-workflow/main/summary_2015_2026_chart_found.svg)

Repositories were found for 4,312 papers (4,258 distinct repositories): linked in the abstract, on
a project page, in the paper or its arXiv version, or found by a GitHub search. The share of papers
with a repository rose to about 24% at ICRA and 21% at IROS by 2025; the journals stay lower. The
2026 conference points are early snapshots: some of their code was not yet released when checked.

## The repositories here

About 3,870 repositories, each a copy of one paper's code, named **`<owner>__<repo>`** after the
original (`github.com/<owner>/<repo>`):

- **Forks** of the original GitHub repositories, and **mirrors** (all branches and tags) of openly
  licensed repositories hosted elsewhere (GitLab, Bitbucket, institutional servers).
- **Snapshots, not maintained:** made from November 2026 on and not kept in sync. The original
  repository is the place for the latest version, issues and pull requests.
- **The original licence applies.** Each copy keeps its authors' licence and history; this
  organization claims nothing over the code.

Copies exist so the code stays reachable for anyone reproducing these papers, even if an original
moves or disappears. Most links come from the papers themselves (abstract, project website or the
paper's PDF); a smaller set, marked as such in the browser, was found by searching GitHub for the
paper's title and authors and checked by hand.

## Docker replications

Since December 2026 the copies are also being rebuilt and run: each repository gets a Dockerfile and
a headless demo of the paper's method, without changing the original files. So far 576 repositories
(587 papers) of ICRA, IROS and RA-L that use no deep-learning framework have been tried:

- ✅ **248 papers replicated:** the demo built and ran with the expected output.
- 🟡 **292 partly replicated:** the code builds, but only part of it could be verified.
- ⛔ **41 not replicable** (Unity or HoloLens projects, hardware-only releases, web pages instead of code, missing data), and
  5 skipped because their main content is neural-network training; 1 failed.

Most repositories needed at least one fix: dependencies that are no longer available, expired
package keys, hard-coded paths. In each copy, the branch **`osrr-replication`** holds the Dockerfile,
the demo and the replication log (`docker/REPLICATION_LOG.md`), and 240 of the built images are
published as [packages of this organization](https://github.com/orgs/OpenSourceRoboticsRepos/packages).
The [paper browser](https://opensourceroboticsrepos.github.io/) shows each paper's status, with a
link to its log.

## Requests

If you are an author and want a copy removed or corrected, or a link to your code is wrong or
missing, please open an issue in
[osrr-workflow](https://github.com/OpenSourceRoboticsRepos/osrr-workflow/issues).
