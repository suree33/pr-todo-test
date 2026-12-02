# pr-todo-test

Test fixtures for [`gh-pr-todo`](https://github.com/Suree33/gh-pr-todo) and [`gh-pr-todo-action`](https://github.com/Suree33/gh-pr-todo-action).

## GitHub Actions fixture matrix

Permanent fixtures live in `fixture/action-*` branches and have intentionally open pull requests so both branch and numeric PR targets resolve consistently. Do not merge these pull requests. Do not update these branches unless every expected head, expected count, and downstream workflow is updated in the same change.

| Fixture | Branch | PR | Expected head | Expected count | Covers |
| --- | --- | --- | --- | ---: | --- |
| Clean | `fixture/action-clean` | [#17](https://github.com/Suree33/pr-todo-test/pull/17) | `22ed5f3b00b8f1cb7a891c8c4748948d2ba64851` | 0 | Zero findings, successful scans |
| Mixed markers | `fixture/action-mixed-markers` | [#18](https://github.com/Suree33/pr-todo-test/pull/18) | `a55c80e05ed544e338aba5589eb5c8a8273cd3d7` | 6 | All built-in marker types, filtering inputs, CI failure behavior |
| Remote config | `fixture/action-remote-config` | [#19](https://github.com/Suree33/pr-todo-test/pull/19) | `8a5b5cd057dc617b23f15a942cec24f262771d8a` | 2 | Head-branch `.github/gh-pr-todo.yml`, custom marker types, ignored types, ignored paths |
| Annotations | `fixture/action-annotations` | [#20](https://github.com/Suree33/pr-todo-test/pull/20) | `e28b3ae5b0b1881f0e1c277553231efbcdf0246c` | 4 | Default output, workflow annotations, workflow-command escaping |

Expected counts are pinned to `gh-pr-todo` v1.2.0 behavior.

## Fixture rules

- Keep `.gh-pr-todo.yml` and `.github/gh-pr-todo.yml` out of `main`; remote configuration belongs only in fixture branches.
- Use `fixture/<name>` for permanent fixtures and `qa/<change-or-session>` for temporary QA fixtures.
- Do not reuse a permanent fixture branch for QA of an unrelated change.
- When a fixture changes, record the new expected head and count here and update `gh-pr-todo-action` workflow expectations before relying on it.
