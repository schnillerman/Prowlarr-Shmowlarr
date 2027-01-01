#### Database Migration
{{MIGRATIONS}}

#### Description
Opened automatically by the workflow "Fork upstream release": merges the upstream release [{{TAG}}]({{URL}}) (commit {{COMMIT}}) into `main`. The workflow merges no pull request, publishes nothing and deploys nothing.

The fork keeps its own `.github/workflows`. Upstream changes of these files that the merge leaves out (port by hand what is wanted):

{{WORKFLOWS}}

#### Screenshot (if UI related)
None.

#### Todos
- [ ] Before merging: set the base image in `Dockerfile.fork` (`lscr.io/linuxserver/prowlarr`) to the version of {{TAG}}. Otherwise the new interface runs on the old program.
- [ ] CI is green: the runs started by the workflow are listed under the checks of the head commit; the `pull_request` runs wait for "Approve workflows to run". "Publish image" only builds on this branch and pushes no image.
- [ ] The change of the fork (search from the page header on the search results page) still works, or upstream has it now and it is dropped.
- [ ] The base release in `README.md` is updated.
- [ ] Merging into `main` publishes a new image.

#### Issues Fixed or Closed by this PR
None.
