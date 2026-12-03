# Al Ummah Now organisation profile

هذا المستودع هو المستودع المسمّى `.github` في منظمة الأمة الآن على GitHub. يحمل صفحة تعريف المنظمة، وهو المكان الذي تقرأ منه GitHub ملفات صحة المجتمع الافتراضية وقوالب سير العمل المشتركة للمنظمة كلها. لا يحتوي على شيفرة تطبيقات، ولا يشغّل أي سير عمل.

This is the Al-Ummah-Now organisation's `.github` repository on GitHub. It holds the organisation profile, and it is where GitHub looks for organisation-wide default community health files and shared workflow templates. It contains no application code and runs no workflows.

## What is here

| Path | What it is |
|---|---|
| [`profile/README.md`](profile/README.md) | The organisation profile shown at [github.com/Al-Ummah-Now](https://github.com/Al-Ummah-Now): what Al Ummah Now is, its public links, a table of every repository, and how to contribute or report a problem |
| `README.md` | This file |

That is the whole repository. There is no `.github/workflows`, no build and no deploy: the default branch is `main`, and a change merged to `main` is live at once.

## The organisation profile

GitHub shows `profile/README.md` on the organisation page because this repository is public and named `.github`. The profile is written in Arabic and English, and its repository table is the one map of the organisation. Update it there when a repository is added, renamed or archived, rather than listing repositories here too.

To change the profile:

1. Open a pull request against `main` that changes `profile/README.md`.
2. Keep it short. Link to each repository's own README for detail.
3. Use only public links. Do not add test environments, internal hostnames or personal contact details.

## Default community health files

GitHub can read default community health files for every repository in the organisation from this repository: `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `FUNDING.yml`, `ISSUE_TEMPLATE/` and `PULL_REQUEST_TEMPLATE.md`. A file placed at the root of this repository applies to every repository that does not have its own; a repository's own file always takes precedence.

**None are stored here today.** Each repository carries its own, and they differ, so check the repository you are working in:

| File | Where it lives today |
|---|---|
| `SECURITY.md` | At the root of every repository except [AlUmmahNowWiki](https://github.com/Al-Ummah-Now/AlUmmahNowWiki) |
| `CONTRIBUTING.md` | [AlUmmahNow](https://github.com/Al-Ummah-Now/AlUmmahNow/blob/main/CONTRIBUTING.md), [AlUmmahNowAuth](https://github.com/Al-Ummah-Now/AlUmmahNowAuth/blob/main/CONTRIBUTING.md) and [AlUmmahNowCMS](https://github.com/Al-Ummah-Now/AlUmmahNowCMS/blob/main/CONTRIBUTING.md); the wiki's guide is [guides/contributing.md](https://github.com/Al-Ummah-Now/AlUmmahNowWiki/blob/main/guides/contributing.md) |
| `CODE_OF_CONDUCT.md` | [AlUmmahNowAuth](https://github.com/Al-Ummah-Now/AlUmmahNowAuth/blob/main/CODE_OF_CONDUCT.md) and [openauth](https://github.com/Al-Ummah-Now/openauth/blob/master/.github/CODE_OF_CONDUCT.md) |
| `SUPPORT.md` | [AlUmmahNowAuth](https://github.com/Al-Ummah-Now/AlUmmahNowAuth/blob/main/SUPPORT.md) |
| Pull request template | `.github/` in [AlUmmahNow](https://github.com/Al-Ummah-Now/AlUmmahNow/tree/main/.github), [AlUmmahNowAuth](https://github.com/Al-Ummah-Now/AlUmmahNowAuth/tree/main/.github), [AlUmmahNowUI](https://github.com/Al-Ummah-Now/AlUmmahNowUI/tree/main/.github) and [AlUmmahNowCMS](https://github.com/Al-Ummah-Now/AlUmmahNowCMS/tree/main/.github) |
| `dependabot.yml` | `.github/` in [AlUmmahNow](https://github.com/Al-Ummah-Now/AlUmmahNow/tree/main/.github), [AlUmmahNowAuth](https://github.com/Al-Ummah-Now/AlUmmahNowAuth/tree/main/.github) and [AlUmmahNowTools](https://github.com/Al-Ummah-Now/AlUmmahNowTools/tree/master/.github) |

To make one of these the organisation default, add the file to the root of this repository (or to `ISSUE_TEMPLATE/` for issue forms) in a pull request, and add a row to the table above.

## Shared workflows

This repository has no `workflow-templates/` directory and no reusable workflow. Two kinds of shared workflow could live here:

- **Workflow templates**: a `workflow-templates/` directory holding a workflow file and a matching `<name>.properties.json` metadata file. They appear under the organisation's name when someone starts a new workflow in another repository. See [Creating workflow templates for your organization](https://docs.github.com/actions/sharing-automations/creating-workflow-templates-for-your-organization).
- **Reusable workflows**: a workflow under `.github/workflows/` with a `workflow_call` trigger, which other repositories call with `uses: Al-Ummah-Now/.github/.github/workflows/<file>.yml@<ref>`.

Today, reusable workflows (`workflow_call` triggers) live inside the application repositories that use them, for example [AlUmmahNow's `secrets-check.yml`](https://github.com/Al-Ummah-Now/AlUmmahNow/blob/main/.github/workflows/secrets-check.yml) and [AlUmmahNowCore's `build.yml`](https://github.com/Al-Ummah-Now/AlUmmahNowCore/blob/main/.github/workflows/build.yml). None of them is called from another repository yet. If one becomes shared, move it here with a pinned ref, or keep it where it is and document it in the profile.

## Where to find more

- The public site: [www.alummahnow.net](https://www.alummahnow.net)
- How it works and how it is built: [alummahnow.dev](https://alummahnow.dev)
- Documentation for every repository: [AlUmmahNowWiki](https://github.com/Al-Ummah-Now/AlUmmahNowWiki)
- Contributing guide: [guides/contributing.md](https://github.com/Al-Ummah-Now/AlUmmahNowWiki/blob/main/guides/contributing.md)

To report a security problem in any repository, please don't open a public issue. Use **Security → Report a vulnerability** in that repository.
