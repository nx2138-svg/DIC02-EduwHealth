# Contributing

## Does forking affect the original repository?

No. When you fork this repository and make changes on your fork, **those changes stay entirely in your fork**. They do not touch the original repository in any way.

Here is what actually happens:

1. **Fork** – GitHub creates an independent copy of the repository under your account. The two repositories share history at the moment of the fork but are otherwise separate.
2. **Clone** – You download your fork to your local machine. Your `origin` remote points to your fork, not to the original repository.
3. **Commit and push** – Any commits you push go to your fork only.
4. **Pull Request** – If you want your changes to be considered for inclusion in the original repository, you open a Pull Request. The maintainer of the original repository reviews the Pull Request and decides whether to merge it. Until that merge happens, the original repository is untouched.

In short:

| Action | Affects your fork | Affects the original repository |
|---|---|---|
| `git commit` | Yes | No |
| `git push` (to your fork) | Yes | No |
| Open a Pull Request | No | No (only proposes a change) |
| Pull Request merged by maintainer | No | Yes |

## How to contribute

1. Fork the repository on GitHub.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<your-username>/DIC02-EduwHealth.git
   cd DIC02-EduwHealth
   ```
3. Add the original repository as an upstream remote so you can stay up to date:
   ```bash
   git remote add upstream https://github.com/nx2138-svg/DIC02-EduwHealth.git
   ```
4. Create a feature branch:
   ```bash
   git checkout -b my-feature
   ```
5. Make your changes, commit, and push to your fork:
   ```bash
   git add .
   git commit -m "Describe your change"
   git push origin my-feature
   ```
6. Open a Pull Request from your fork's branch to the `main` branch of the original repository.

## Keeping your fork up to date

To pull in changes from the original repository after the initial fork:

```bash
git fetch upstream
git checkout main
git merge upstream/main
```
