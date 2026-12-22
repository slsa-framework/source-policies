# SLSA Source Policies

The public record of what repositories declare about their
[SLSA Source Track](https://slsa.dev/spec/v1.2/source-requirements) level:
which branches they protect, at which level, and since when.

Each repository that adopts the Source Track with
[source-tool](https://github.com/slsa-framework/source-tool) has one small
JSON file here. The tools that compute and verify source levels read it from
this repository, never from the repository it describes.

## Why the policy is not kept in the repository itself

A SLSA source level is a claim about history: this branch has been protected
at this level, without a gap, since a given date. A verifier needs to know
what the repository committed to, and from when, to tell whether the
protections it sees today cover the revision it is looking at.

If that declaration lived in the repository, whoever controls the repository
could rewrite it. They could turn the protections off, push a change, turn
them back on and adjust the date, and nothing would show.

Keeping it here closes that gap:

- **It is outside the repository's control.** Changing a policy takes a pull
  request to this repository, in public and with a history of its own.
- **Backsliding leaves a trace.** A repository that drops its protections has
  to move its `since` date forward to get a passing level again, and the new
  date no longer covers the revisions made in between.
- **It is a public declaration.** Anyone can see what a project says about
  its source, before trusting what a tool reports about it.

## What a policy says

Policies are at `policy/github.com/<owner>/<repository>/source-policy.json`:

```json
{
  "canonical_repo": "https://github.com/example-org/widget",
  "protected_branches": [
    {
      "name": "main",
      "since": "2026-03-01T12:00:00.000Z",
      "target_slsa_source_level": "SLSA_SOURCE_LEVEL_3"
    }
  ],
  "protected_tag": {
    "since": "2026-03-01T12:00:00.000Z",
    "tag_hygiene": true
  }
}
```

| Field | Meaning |
| --- | --- |
| `canonical_repo` | The repository the policy is about |
| `protected_branches` | The branches meant for consumption. A branch not listed is not claimed to be protected |
| `protected_branches[].target_slsa_source_level` | The source level the branch commits to |
| `protected_branches[].since` | When the controls for that level were in place. All of them must have been enabled at or before this time |
| `protected_branches[].require_review` | The branch requires changes to be reviewed |
| `protected_branches[].org_status_check_controls` | Status checks the project requires on the branch, each recorded as a property of its own (`ORG_SOURCE_...`) with its own `since` |
| `protected_tag` | The project protects its tags from being moved or deleted (`tag_hygiene`), and since when |

The schema is
[`policy.proto`](https://github.com/slsa-framework/source-tool/blob/main/proto/v1/policy.proto)
in source-tool.

## How it is used

1. A repository enables the source controls and installs the provenance
   workflow (`sourcetool setup`).
2. At every push, the workflow records the controls in force as source
   provenance and compares them with the policy here. When the revision
   meets the policy it issues a verification summary (VSA) stating the level.
3. `sourcetool verify` and the
   [verify action](https://github.com/slsa-framework/actions) check a commit
   or a tag against the same policy.

A repository with no policy here is evaluated with a default one that claims
no protection. It can still produce provenance, but it gets no level above
the lowest until it declares one.

## What this repository is not

- **Not where the controls are configured.** Branch and tag protections live
  in the repository's own settings. The policy states what they are supposed
  to be.
- **Not a certification.** A merged policy is a declaration by the project.
  The level of a revision comes from verifying its provenance against the
  policy, not from the policy being here.
- **Not the attestations.** Source provenance and VSAs are stored with the
  repository they are about (in git notes, by default).

## Adding your repository

Once the controls are in place, let source-tool write the policy from what
it finds enabled and open the pull request:

```bash
sourcetool policy create yourorg/yourrepo
```

With `--pr=false` it prints the policy instead, to commit by hand at
`policy/github.com/yourorg/yourrepo/source-policy.json`.

To read the policy of any repository:

```bash
sourcetool policy view yourorg/yourrepo
```

See source-tool's
[getting started guide](https://github.com/slsa-framework/source-tool/blob/main/GETTING_STARTED.md)
for the whole setup.

## Changing a policy

Open a pull request with the new file. Keep in mind what the dates mean:

- **Raising a level** needs a `since` at or after the moment the controls of
  the new level were enabled.
- **A `since` date cannot move back** past a time the protections were off.
- **Adding a status check control** has its own `since`, so it does not
  reset the continuity of the branch.

<!-- TODO: what maintainers check before merging a policy, and who may
     submit one for a repository they do not own. -->

## Related

- [source-tool](https://github.com/slsa-framework/source-tool): sets up the
  controls, writes policies and verifies revisions.
- [actions](https://github.com/slsa-framework/actions): the workflow that
  generates source provenance and the action that verifies it.
- [The SLSA Source Track](https://slsa.dev/spec/v1.2/source-requirements).
