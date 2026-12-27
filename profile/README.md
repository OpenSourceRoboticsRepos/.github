# Open Source Robotics Repos

Copies of the source code that robotics researchers released with their papers, collected by a
survey of all 44,277 papers of **ICRA, IROS, T-RO and the RA Magazine 2015–2026** and **RA-L
2016–2026**: 9,235 papers mention code in their full text or metadata, and 6,483 of them link
their own repository, in the abstract, on the project page, in the arXiv record or in the paper's
full text (workflow 2.0, December 2026); a GitHub search found the code of 308 more.

- 🔎 **Browse the papers:** https://opensourceroboticsrepos.github.io/ — search and filter by venue,
  year, where the code link was found, what each repository needs (Docker, ROS, pixi) and whether
  it was replicated in Docker.
- ⚙️ **How it was made:** [osrr-workflow](https://github.com/OpenSourceRoboticsRepos/osrr-workflow) —
  the scripts, the hand-checked link lists and the results.
- 📦 **Cite it:** archived on Zenodo,
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24945690.svg)](https://doi.org/10.5281/zenodo.24945690)
  (this DOI always points to the latest version; each version also has its own).

![Share of each year's papers that link their own code repository, by venue, 2015–2026](https://raw.githubusercontent.com/OpenSourceRoboticsRepos/osrr-workflow/main/2.0/summary_2_0_chart.svg)

The share of papers that link their code rose to about a third at ICRA (31.5%) and a quarter at
IROS (23.6%) by 2025, and the journals follow (T-RO 27% in 2025, RA-L 18% in 2024). The 2026
points are early snapshots: some code was not yet released when checked.

## The repositories here

About 6,700 repositories, each a copy of one paper's code, named **`<owner>__<repo>`** after the
original (`github.com/<owner>/<repo>`):

- **Forks** of the original GitHub repositories, and **mirrors** (all branches and tags) of openly
  licensed repositories hosted elsewhere (GitLab, Bitbucket, institutional servers).
- **Snapshots, not maintained:** made from November 2026 on and not kept in sync. The original
  repository is the place for the latest version, issues and pull requests.
- **The original licence applies.** Each copy keeps its authors' licence and history; this
  organization claims nothing over the code.

Copies exist so the code stays reachable for anyone reproducing these papers, even if an original
moves or disappears. Every link comes from the paper itself, its arXiv version or its project page,
and was checked by hand. Some copies were made for an earlier version of the survey and remain here.

## Docker replications

Since December 2026 the copies are also being rebuilt and run: each repository gets a Dockerfile and
a headless demo of the paper's method, without changing the original files. So far 999 repositories
(1,007 papers of the survey) of ICRA, IROS and RA-L have been tried, first those that use no
deep-learning framework and, since mid-December, some that do:

- ✅ **277 papers replicated:** the demo built and ran with the expected output (since 11 December
  2026, only when its numbers are close to the paper's or match the repository's own reference results).
- 🟡 **647 partly replicated:** the code builds, but only part of it could be verified.
- ⛔ **71 not replicable** (Unity or HoloLens projects, hardware-only releases, web pages instead of code, missing data), and
  10 skipped because their main content is neural-network training; 2 failed.

Most repositories needed at least one fix: dependencies that are no longer available, expired
package keys, hard-coded paths. In each copy, the branch **`osrr-replication`** holds the Dockerfile,
the demo and the replication log (`docker/REPLICATION_LOG.md`), and 298 images are
published as [packages of this organization](https://github.com/orgs/OpenSourceRoboticsRepos/packages).
The [paper browser](https://opensourceroboticsrepos.github.io/) shows each paper's status, with a
link to its log.

## Requests

If you are an author and want a copy removed or corrected, or a link to your code is wrong or
missing, please open an issue in
[osrr-workflow](https://github.com/OpenSourceRoboticsRepos/osrr-workflow/issues).
