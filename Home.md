Welcome to the **Software Evolution** group assignment. Each group will have to work as a collaborative team on the assignment, following all best practices of collaborative software development and software evolution. This repository serves as the **base code** for the assignments. All teams start from this basis and have to build new features or improvements on top of it.

# Evaluation

The group work will not be evaluated on the end result (i.e. the final working product), but on the iterative collaborative test-driven and quality-driven process that was followed to create this project.
The requirements that will be evaluated for each group are enumerated below. Please respect all these requirements throughout the course of the project.

# Requirements

1. **Use of GitHub features.** All useful features offered by the GitHub platform and git-based development should be used during the project, as one of the goals of the assignment is to get practical experience with GitHub-based collaborative development.
2. **Issues.** The functionality that each group is required to implement is provided as a list of *issues* under the Issues tab of this repository. Issues labeled as *required* **must** be implemented by each group as a first priority. In addition to this, group members need to implement as many as possible of the other issues.  
3. **Individual contributions.** The group must ideally follow a branch-based development process to implement all the issues. Each issue or change will be implemented in a separate branch that, possibly after review by other team members, will get integrated through a pull request into the main branch. A recommended branching process is [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) but variations of this process may be used.
4. **Version and release management.** Groups *must* follow an incremental release process, using GitHub's **release** mechanism to create a new fully functional version of the application after every single implemented issue. Releases must have associated git **tags** that follow a [Semantic Versioning](https://semver.org) compliant versioning scheme.
5. **Automated builds and CI/CD.** The project *must* use GitHub Actions workflows to ensure an automated CI/CD (continuous integration and continuous deployment) process. Every commit in the main branch should be compilable and buildable without any errors. 100% of all unit tests and BDD tests should also succeed. 
6. **Quality, dependency and security analysis.** For  every commit to the main branch, there should be an automated software quality analysis, using tools like Sonar, PMD, ). There should also be an automated dependency analysis using GitHub's Dependabot. Finally, there should be an automated security analysis using GitHub's CodeQL, and possibility third-party security analysis tools.
7. **Automated testing.** Every source code change *MUST* be tested using the unit testing framework, as well as BDD-based scenarios. Test coverage analysis should be automated, and test coverage should be high. For each modification or addition of new code, unit tests and BDD tests need to be added or modified as well.
8. **Use of AI tools.** Groups and individual group members are *allowed* to use AI tools during any phase of the collaborative development process, and for any purpose. However, when doing so, it is **required** to explicitly document and announce wherever appropriate (e.g. in the source code, in the documentation, in the form of issue and pull request comments, in the wiki of the repository and so on) *when*, *why* and *how* AI was used, by *whom* and which specific AI tool (including its specific version and underlying model).

# TO BE PROCESSED:

- use of a changelog.md?
- use of "conventional commits"
- evaluate participation of individual group members (based on their commit activity, issue + PR + commenting activity + any other types of events that are visible through the GitHub repo). No visibility through GitHub will be considered as no participation.
- Dependabot + security analysis tools + quality analysis tools + GitHub CoPilot
- ensure reproducible / platform independent software 
