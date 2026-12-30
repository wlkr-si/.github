# Studio standards

These are defaults for WLKR.SI projects. Existing project instructions, licenses and release processes take precedence.

## A useful front door

A README says what the project does, shows a real example and gives the shortest working start. Name platform requirements and current limitations. Link documentation, issue reporting and the actual license.

## One footer

Every page of every WLKR.SI project ends with the [Site footer](https://wlkr.si/prism/web/components/site-footer) from Prism: the name, then ©year WLKR.SI · GitHub · X, and nothing else. GitHub goes to the project's repository when it is public, otherwise to the studio. The app or page fills the first screen and the footer sits below the fold, so nobody lands on it. Never write "Part of WLKR.SI", and put no studio badge in a README.

## Small changes with evidence

Keep each change focused and reversible. Check behavior that could break, including failure paths. Run the project's checks and report what passed and what was skipped. Never weaken a check to make a release pass. Record the source commit for a release.

## Checks you can run

Start from the folder the table names and follow the repository's README to install the pinned tools and dependencies. This public workflow runs for pull requests and changes to `main`:

| Project | Local check | Runtime checked in CI | Results and exact workflow |
| --- | --- | --- | --- |
| [Prism](https://github.com/wlkr-si/prism) | `pnpm release:check` in `web/` | Node 26.8.2, pnpm 11.15.0 | [Latest runs](https://github.com/wlkr-si/prism/actions/workflows/release-check.yml) · [Workflow](https://github.com/wlkr-si/prism/blob/main/.github/workflows/release-check.yml) |

Open the latest run for its current result. Application deployments use their own live checks and undo process; a successful source workflow does not publish a release. Keep this table aligned when a project's documented checks change.

## Ship, then check

Use existing infrastructure and the project's documented release process. Save the previous working release before changing a live service. Check the deployed version and the user action at the live address. Undo a failed release before starting more work. A local test, upload receipt and live result are different kinds of evidence.

## Design with intent

Use the Prism design system at [wlkr.si/prism](https://wlkr.si/prism). It says what every project keeps, how one chooses its look, and where the parts and the logo are. wlkr/ui is another name for the same thing. When a project turns up something that belongs in Prism, show Shane, then add it once they say yes.

## Honest maintenance

Describe released, experimental and unavailable capabilities accurately. Keep known limitations, install instructions and compatibility current. Preserve upstream attribution and project-specific licensing. Do not publish private source or make support, legal status or availability claims without evidence.

## Respect resources

Use the existing local-first checks. Do not enable paid hosted runners or add services as a side effect of a contribution. Keep credentials outside source and browser bundles. Remove disposable builds and recordings after verification; preserve source, active work and user data.
