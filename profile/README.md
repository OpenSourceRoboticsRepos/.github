# Open Source Robotics Repos

Copies of the source code that robotics researchers released with their papers, collected by a
census of the 42,495 papers of **ICRA, IROS, RA-L, T-RO and the RA Magazine, 2016–2026**. A full-text
search returns 8,020 papers that name a code host or a Google Sites page; 5,835 of them (13.7% of all
papers) link their own repository, and for 5,244 it holds code today.

- 🔎 **Browse the papers:** https://opensourceroboticsrepos.github.io/ — search and filter by venue,
  year, where the code link was found, the state and licence of the repository, and whether it was
  replicated in Docker.
- ⚙️ **How it was made:** [osrr-workflow](https://github.com/OpenSourceRoboticsRepos/osrr-workflow) —
  the scripts, the hand decisions and the results.
- 📦 **Cite it:** archived on Zenodo,
  [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24945690.svg)](https://doi.org/10.5281/zenodo.24945690)
  (this DOI always points to the latest version; each version also has its own).

![Share of each year's papers that link their own code repository, by venue, 2016–2026](https://raw.githubusercontent.com/OpenSourceRoboticsRepos/osrr-workflow/main/3.0/summary_chart.svg)

In 2025, 28.7% of ICRA papers, 21.9% of IROS papers, 22.3% of T-RO papers and 12.6% of RA-L papers link
their code. The shares are lower bounds, since the full-text search misses links in first-page
footnotes and, in some years, in all footnotes.

## The repositories here

About 6,800 repositories, each a copy of one paper's code, named **`<owner>__<repo>`** after the
original (`github.com/<owner>/<repo>`):

- **Forks** of the original GitHub repositories, and **mirrors** (all branches and tags) of openly
  licensed repositories hosted elsewhere (GitLab, Bitbucket, institutional servers).
- **Snapshots, not maintained:** made from November 2026 on and not kept in sync. The original
  repository is the place for the latest version, issues and pull requests.
- **The original licence applies.** Each copy keeps its authors' licence and history; this
  organization claims nothing over the code.

Copies exist so the code stays reachable for anyone reproducing these papers, even if an original
moves or disappears. 5,282 of the 5,736 repositories linked by the papers of the census have a copy here;
the other copies were made for an earlier, broader version of the census, or were found by searching GitHub, and remain here.

## Docker replications

Since December 2026 the copies are also being rebuilt and run: each repository gets a Dockerfile and
a headless demo of the paper's method, without changing the original files. So far 826 repositories
(833 papers of the census) of ICRA, IROS and RA-L have been tried, first those that use no
deep-learning framework and, since mid-December, some that do:

- ✅ **222 papers replicated:** the demo built and ran with the expected output (since 11 December
  2026, only when its numbers are close to the paper's or match the repository's own reference results).
- 🟡 **544 partly replicated:** the code builds, but only part of it could be verified.
- ⛔ **56 not replicable** (Unity or HoloLens projects, hardware-only releases, web pages instead of code, missing data), and
  9 skipped because their main content is neural-network training; 2 failed.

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
