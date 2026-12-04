# Changelog

Notable changes to the plugins in this repository. The format follows [Keep a Changelog](https://keepachangelog.com), and versions refer to individual plugins (see [docs/versioning.md](docs/versioning.md)).

## Unreleased

### Added

- New plugin `openehr-specs-maintenance` (0.1.0), for the people who maintain the specifications, such as the SEC. Its skills: `sec-agenda` drafts the Confluence page for the next SEC call from the standard template (Date, Participants, Discussion topics, Action items) and carries over what the previous call left open, as follow-up rows, moved topics and open action items; it shows the draft and writes only on a yes. `update-slides` builds the specification update decks (SEC update, and the Board update cut from it) as HTML slides from a neutral template, with fixed sections, numbers from `scripts/activity.py`, and a share-safe check before a deck is shared. `sec-waiting` prints a read-only reminder list: per SEC member, the pull request reviews requested from them and the Jira questions put to them that are still open, ready to paste into Discourse. `sec-waiting` ships without personal data; Discourse usernames and pinned tickets come from the user's own settings file (`SEC_WAITING_CONFIG` or `config.local.json`).
- `tracker-writing` skill: Jira issues, Jira comments and GitHub pull request bodies in a fixed structure with hard word caps (issue 120, PR 80, comment 40). When content does not fit, the agent shows the draft and asks before posting; it never cuts silently. Before/after examples in `references/examples.md`.
- `tracker-writing`: issues and pull requests open with a `**TL;DR:**` line. Details are shorter and bullet-based (issue 300 words to aim for, 600 hard; pull request 150, 300 hard): the level, decisions, checks and open points stay, and only the changed phrase is quoted.
- `tracker-writing`: a new Jira issue gets Component/s, Affects Version/s and, when known, Fix Version/s, chosen only from the values that already exist in the target project. The agent never creates a component or version, and leaves the field empty when nothing fits.
- `screener` skill: a read-only personal screen in two parts. What you can close first: your pull requests that have the approvals their level label needs (`fix` one, `minor` two plus the week of notice counted from the second approval, `major` three), tickets whose pull request is merged but which are still open, and Resolved tickets whose release is out or which lack a Fix Version. Then who is waiting on you: review requests, unanswered questions on pull requests and Jira tickets, requested changes. It merges and closes nothing.
- `ticket-brief` skill: a read-only brief of a Jira ticket. It gives the ask, the state checked against `master` of the spec repos, a two-line fix proposal, the level under the SEC change workflow (Fix, Minor change or Major change) with the impact, and the clearly related pull requests, tickets and Discourse threads. Several keys give a table.
- Subagents `fix-drafter` and `fix-challenger`: after a single-ticket brief, `ticket-brief` starts them in the background. `fix-drafter` works the fix out into pull requests with the current and proposed text and the level of each; `fix-challenger` checks it as a critical SEC member would and returns a short final proposal: an effort label (Quick win, Medium, High), a level label per pull request (`Mixed` when they differ), a draft Jira comment, and only the challenge points still open ("no complaints" otherwise); a quick win fits on one screen. Both are read-only.

### Changed

- `governance`: new `references/minor-change-notice.md`. When the pull request of a Minor change has its two approvals, the agent drafts the notice for the Discourse topic "MINOR Change reviews": one reply per change with the ticket, the pull requests and the end of the notice period (two weeks, as in the notices so far), pinging every SEC member, and a comment for the collection pull request that states the two approvals and the date the notice period ends. The file holds the checks before the notice, the template and the SEC members with their Discourse usernames as of 2026-12-04. `screener` looks for the notice in that topic.
- `governance`: the change checklist gets a section "Label, component and Fix Version": the level label on every pull request, Component/s on the ticket, the Minor change notice, and the Fix Version when the ticket is closed.
- `governance`: new `references/change-checklist.md`, the list of what a change has to touch and the order to work through it: the BMM first when a class, attribute, function or invariant changes (then regenerate the class tables), the hand-written text, the examples, the downstream artefacts (ITS-BMM mirrors, XML and JSON schemas, OpenAPI, the ADL and AQL grammars, the terminology), and Archie. An Archie pull request stays a draft until the specification change is approved and is not part of the collection. `fix-drafter` and `fix-challenger` work from this list instead of their own, and `tracker-writing` records the result in one line of the collection pull request.
- `governance`, `tracker-writing`, `screener`: the Fix Version is set only by people with the Jira Resolve Issues permission, in two cases. A ticket closed as solved gets the `Release NEXT` version of each component its merged pull requests touched (`RM Release NEXT` on `SPECPR`, `Release NEXT` on a component tracker). Once the SEC settles a release number, it moves the `Release NEXT` tickets it takes to the numbered version and adds the others it wants in the release. No Fix Version means not solved: opening a pull request or creating a ticket sets none (release checklist, ballot post).
- `governance`, `screener`: a ticket closes when its pull requests are merged, as the SEC change workflow says ("merging closes it"), instead of staying Resolved until the release. The Fix Version lists the ticket in the release. The skill says how to close with a resolution on `SPECPR` and on the component trackers, since the direct Closed transition sets none. The release checklist now checks that every ticket of the Fix Version is closed and marks the version released; `screener` lists merged tickets and tickets left Resolved as Close.

- `tracker-writing` skill: a Jira issue and a pull request body now have two parts. The summary part keeps its structure and cap (120 and 80 words) and stands alone; a Details part follows with everything that was prepared, in fixed sections (issue: current state, problem, proposal, impact, references; pull request: what changed, decisions, impact, review, open), aiming for 1,000 words and never over 1,500 (5 to 7 minutes' reading). Comments stay summary only, 40 words.
- `governance` skill: follows the change workflow the SEC approved on 2026-11-09 as a one-month trial. Every change to a Trial or Stable specification is a Fix (one SEC approval on the pull request), a Minor change (two approvals, then one week's notice on Discourse; a veto moves it up) or a Major change (Change Request ticket, candidate solutions, optional ballot, SEC vote, pull request with three approvals). Releases are not voted on; minor and major releases get a 30-day community ballot. A change spanning several repositories has one collection pull request that carries the approvals for all. The full rules are in `references/change-workflow.md`; the Jira ticket flow stays until Jira is changed.
- `governance` skill: new `references/ballot-post.md`, the template for the 30-day community ballot post on Discourse (what the release carries with every ticket linked, the development build, what changed, how to comment, closing date), how HL7, W3C and IETF run the same review, and the open Antora release-view issue. The release checklist and release steps include the ballot.
- `governance` and `tracker-writing` skills: opening a pull request allocates its ticket to the next release of every component the pull request touches, one Fix Version per component; several pull requests for one change give several. This is the default; anyone may change it later to move a change out of a release.
- `tracker-writing` and `governance` skills: a change spread over several pull requests says so in the descriptions. The collection pull request states that approving it approves the whole change and lists the others by full URL under `Related:`; each other pull request names the collection and says to approve there.
- `governance` skill: documents the Jira ticket flow Resolve → release → Close. A CR or PR is Resolved (Fixed, Fix Version set) when its change is merged, stays Resolved until the component release is published, and is Closed only then. The transition table lists the fields each step requires (Affects and Fix Version, Analyst, Due date, Priority, Impact Analysis, Change Description, Acceptance). The release checklist and release steps say the same.

## openehr-specs 0.6.0 (2026-10-09)

### Added

- `bmm-authoring` skill: write a component's BMM schema (the P_BMM JSON in `computable/BMM/`) from scratch, or change one.
  - The reference covers every class, property, type and function kind, and the spec features `bmm-publisher` ignores.
  - `assets/openehr_demo_0.1.0.bmm.json` is a worked example with one of each common construct.
  - `scripts/check_bmm.py` (read-only, Python 3.8+) reports mistakes that `bmm-publisher` accepts without a warning, such as a misspelt `_type` or key.
  - Names from an included schema not loaded with `-d` go unchecked, and a run with no errors then exits 3, not 0.
  - CI runs its unit tests in the root `scripts/test_check_bmm.py`.
- `scaffold` template set revision 3: a new repository also gets `computable/BMM/<id>.bmm.json` (file id `bmm`, strategy `bmm-seed`).
  - The script lists the schemas the local `ghcr.io/openehr/bmm-publisher` image bundles (`docker run --pull never`, so nothing is downloaded) and copies the highest version for the component.
  - When the image bundles none, it writes an empty schema `openehr_<component>_<first_release>`. The schema has one root package `org.openehr.<name>`, no classes, and BASE in `includes` for other components. bmm-publisher refuses a schema without a package.
  - Without Docker or the image the file is reported as `blocked` and the other files are still written; `--var bmm_schema_id=<id>` creates the empty schema anyway.
  - Existing repositories are not offered a schema; `--overwrite bmm` asks for one.
  - Derived variables can take a regex group (`match` + `group`), which gives the new `bmm_schema_name` and `bmm_rm_release`.
  - The `AGENTS.md` task table and build region send BMM schema edits to `bmm-authoring`.

### Changed

- `scaffold` template set revision 4, README: a root `README.adoc` no longer stands in for `README.md`. The plan reports it as `convert` (a rewrite, or a merge when `README.md` exists too). The skill then runs `git mv README.adoc README.md` and rewrites the markup as GitHub Markdown, by the new reference `references/readme-markdown.md`; the script writes nothing for it. `README`, `README.rst` and `README.txt` are still accepted as they are, and a repo without a README still gets one.
- `scaffold` revision 4, ITS repositories: ITS-XML, ITS-BMM, ITS-JSON and ITS-REST are excluded from BMM work, because they hold no model of their own.
  - The scaffold never offers them a `computable/BMM` schema, even in a new repository, and does not ask Docker.
  - A non-empty `bmm_schema_id` or `bmm_dependencies` is reported as invalid there.
  - `bmm-authoring` creates and edits no schema there and sends the change to the component repo.
  - `class-generation` and `regen-classes` run no `bmm-publisher` command there.
  - `scripts/validate.py` checks that these four skills name every repo that the template set excludes (`files[bmm].excluded_components`).
- `class-generation`, `authoring` and `scaffold` send BMM schema edits to `bmm-authoring`.
- `docs/prompting-guide.md` sends the class-change prompts to `bmm-authoring` and adds a section for a new component's schema.

### Fixed

- `scaffold` ([#10](https://github.com/openEHR/ai-plugins/issues/10)): the class-table command in `AGENTS.md` loaded only BASE with `-d`, so AM 2.4.0, which also includes LANG, rendered its LANG types (`STATEMENT_SET`, `ASSERTION`, ...) as dangling `/classes/<Type>` links.
  - It now mounts and loads every schema the BMM includes, from the sibling clone of that schema's component. The list is the new variable `bmm_dependencies`: BASE first for every component but BASE, then the other includes.
  - BASE stays first even when a schema does not include it. TERM includes nothing, yet needs it for its `String` links.
  - The list is read from the schema on every run (`prefer_inferred`), so a later include is picked up.
  - An include whose sibling clone is missing is left out, with a warning.
  - `base_bmm_schema_id` is now derived from that list and can no longer be passed with `--var`.
  - The template engine gains `{{#each name}}…{{/each}}` over a comma-separated value, and a `component` filter (`openehr_lang_1.1.0` → `LANG`).

## openehr-specs 0.5.0 (2026-10-08)

### Changed

- `class-generation` and `regen-classes` generate from the component repo's own BMM file and its sibling dependencies, mounted under `/in/` and passed by path. A bare schema id loads the copy bundled in the `bmm-publisher` image, which lags the repos and rendered an older model without any error; mounting a directory over `/app/resources` hid the bundled dependencies. `regen-classes` stops when a file is missing instead of falling back to an id.
- `scaffold` template set revision 2: the `AGENTS.md` build region no longer says the repo has no build tooling, and its class-table command loads the sibling BASE BMM with `-d` (new variable `base_bmm_schema_id`, inferred from the `specifications-BASE` clone), so links to BASE types resolve. A new `AGENTS.md` gets a `TODO(scaffold)` marker for the repo's own tooling, and `.claude/CLAUDE.md` says repo guidance belongs in `AGENTS.md` outside the regions. Existing repos upgrade on the next `/openehr-specs:scaffold` run.
- `scaffold` asks to confirm `first_release` only when it creates `manifest.json`, the one file that uses it, and its rules say where `/init`-style guidance goes.
- `amendment-record` covers changes without a Jira ticket: no invented or placeholder key, an offer to raise one, an entry without a reference otherwise, and none when the author says none is needed.
- `authoring` reference `manifest-spec-entry.md`: the expressions example shows the current `ITS-BMM-<COMPONENT>` url expression and `ITS-BMM-BASE` dependency (as in RM) instead of the retired MagicDraw `uml` expressions.

## openehr-specs 0.4.0 (2026-10-07)

### Added

- `scaffold` skill (user-only, `/openehr-specs:scaffold`): initialises a specification repository, or brings an existing one up to the standard file set: `AGENTS.md` (plugin table, Docker build invocation, Jira-key commit and branch conventions), `.claude/CLAUDE.md`, `.claude/settings.json`, `manifest.json`, `.gitignore`, `.asciidoctorconfig`, `LICENSE` and `README.md`. It plans before it writes, reads the component, title, Jira key, BMM schema and licence from the repo, and never overwrites a hand-edited file without being told to. Needs `python3`.
- `scaffold`: `.claude/settings.json` registers the `openehr` marketplace, enables `openehr-specs` and three other plugins, and pre-approves `git add`, `git commit`, `git diff`, WebFetch on `specifications.openehr.org` and three read-only Atlassian MCP calls, as BASE, RM and ITS-REST do today.
- `scaffold`: the file set is versioned. `assets/template-set.json` holds a revision, and each repo records its revision and file hashes in `.claude/scaffold.json`, so a later run upgrades the repo along the recorded migration path.
- `authoring` reference `asciidoc-syntax.md`: admonition, code-block and table conventions, linked from `authoring` and `content-patterns`.
- `docs/quick-start.md` (a first session, from install to an HTML preview) and `docs/prompting-guide.md` (which prompt to use for each authoring situation).

### Changed

- `publish` and `regen-classes` moved from `commands/` to `skills/` as user-only skills (`disable-model-invocation: true`). Claude Code treats `commands/` as the older format, so the plugin no longer ships that directory. The `/openehr-specs:publish` and `/openehr-specs:regen-classes` names are unchanged.
- `amendment-record` takes over the `amend` command: it accepts the same arguments (`argument-hint`), locates the amendment record, checks the working-tree diff, and stops after showing the diff. It no longer pre-approves `Read`, `Edit`, and `Bash` as the command did.
- `publish`, `authoring`, and the release checklist run the published `ghcr.io/openehr/asciidoctor` image instead of `openehr/asciidoctor`.
- `publish` runs only the published image. The local-script branch is gone because it omitted `-q`, so every `{pkg}` class-table include failed. The `specifications-AA_GLOBAL` checkout is still required. `authoring` says to pass `-q` with a local toolchain.
- `publish` and `regen-classes` keep only the runnable steps and guardrails; the background stays in `authoring` and `class-generation`.
- `scripts/validate.py` also checks the `scaffold` template set (templates exist and render, revisions have migration files, the digest matches) and no longer checks a `commands/` directory. CI runs the unit tests in `scripts/test_scaffold.py`.

### Removed

- `/openehr-specs:amend`, folded into `amendment-record`. Use `/openehr-specs:amendment-record <SPECXX-NN[,SPECPR-NN] — summary>` or a plain request. Removing a user-facing entry point is a major change under [docs/versioning.md](docs/versioning.md); it is released as a minor bump because the plugin is below 1.0.
- `docs/spec-style-guide.md`. The admonition, code-block and table conventions moved to `authoring/references/asciidoc-syntax.md`; the rest was already in `content-patterns`, `authoring` and `review`.

### Fixed

- `publish` no longer lists a `[spec-id]` argument, because the publisher builds whole components. It stops and asks when `$ARGUMENTS` is empty and always builds as `development`; a `Release-N.N.N` build belongs to `governance`.
- `publish` no longer trusts the build's `generated <file>` line, which is printed even when `asciidoctor` failed or includes are missing. It compares output timestamps before and after the build, scans the log for `ERROR` and `include file not found`, and reports each HTML file that was not rebuilt. `authoring` carries the same warning.
- `regen-classes` keeps the layout rule (`legacy-adoc` or `asciidoc`) and stops and asks when `$ARGUMENTS` is empty.
- `amendment-record`: a direct run states an assumed version bump and proceeds instead of pausing, and it stops after the diff only when invoked directly, not inside a release or authoring flow.

### Security

- `publish` and `regen-classes` no longer pre-approve every shell command while they run. `allowed-tools` was a bare `Bash`, which also covered `git commit` and `git push`. It now lists only the Docker image each skill runs, plus `docker --version` for `regen-classes`.

## openehr-specs 0.3.0 (2026-10-07)

### Changed

- Skills point to the matching subagents and commands: `review` explains when to review inline or dispatch `spec-reviewer`, `xref-auditor`, or `identifier-grounding`; `authoring`, `class-generation`, and `governance` mention `/openehr-specs:publish`, `/openehr-specs:regen-classes`, and `/openehr-specs:amend`.
- Skill descriptions route to sibling skills more precisely (`authoring`, `governance`, `review`, `content-patterns`, `amendment-record`, `its-rest`, `class-generation`).
- `review` reads every chapter in scope instead of a sample of two or three.
- `its-rest`: added a "Reviewing Changes" section and clearer endpoint and schema steps.
- `class-generation`: the workflow picks the command by layout and says where to place the output.
- `governance`: the release steps ask the user to confirm the Jira state and to approve the push; fix-release steps live in the release checklist.
- Subagent definitions follow the current agent-development format: a prose trigger description, a "When to invoke" section, and a "do not use" pointer to the right sibling.
- `identifier-grounding` is limited to read-only tools plus the `openehr-assistant` type-specification tools; it could previously write files.

### Fixed

- `authoring`: the `master.adoc` template includes the amendment record after the front matter, as the RM specs do; preface contents match the review checks; `PAUSED` is a listed `spec_status`; the non-existent `-a` publisher option is no longer cited.
- `authoring` references: the `manifest.json` `id` rule and the release-attribute pattern match the published specs.
- `amendment-record`: the release-boundary row is documented as labelling the entries below it, matching the template and the RM record; the checklist covers a reused version, the date, and the raiser.
- `review`: the manifest check prefix is `MAN` (was `MANIFEST`), and hardcoded URLs are reported once.
- `its-rest`: the schema `title` and file-name rules no longer contradict `file-formats.md`.
- `regen-classes` no longer sends users without Docker to a dev container that also needs Docker.
- `spec-reviewer` and `xref-auditor` find their reference files by path lookup instead of a repo-relative path.
- `identifier-grounding` counts new and skipped identifiers in its summary line.
- Plugin README: subagent dependencies and command arguments match their definitions.

## openehr-specs 0.2.0 (2026-06-05)

### Added

- Subagent `spec-reviewer`: runs the full review check catalog across a whole spec document.
- Subagent `xref-auditor`: verifies `{openehr_*}` attributes and cross-spec anchors, using the Markdown twin of the target spec.
- Subagent `identifier-grounding`: fact-checks RM, AM, and BASE identifiers in a draft against the published spec.
- Commands (user-invoked): `/openehr-specs:amend`, `/openehr-specs:regen-classes`, `/openehr-specs:publish`.

### Changed

- `scripts/validate.py` also validates subagent and command frontmatter.

## openehr-specs 0.1.0 (2026-06-05)

### Added

- Seven skills for openEHR specification work: `authoring`, `content-patterns`, `amendment-record`, `review`, `governance`, `its-rest`, and `class-generation`.
- Packaging for the Claude Code and Cursor marketplaces.
