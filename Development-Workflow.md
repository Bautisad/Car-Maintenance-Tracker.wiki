
This project uses Git and GitHub for version control.

The workflow is designed to keep changes organized, track progress, and make development easier to manage.

## Repository

Main repository:

```text
https://github.com/Bautisad/Car-Maintenance-Tracker
```

## Branching Strategy

Development work should be completed on feature branches instead of directly on the main branch.

Example branch names:

```text
task/1/project-setup
task/2/frontend-layout
task/3/backend-vehicle-crud
task/4/database-config
task/5/frontend-api-connection
```

## Creating a Branch

```bash
git checkout -b task/3/backend-vehicle-crud
```

## Checking Current Branch

```bash
git branch
```

## Committing Changes

Use clear commit messages that explain what changed.

Examples:

```text
Add vehicle entity
Create vehicle repository
Add vehicle CRUD controller
Build vehicle form component
Connect frontend to vehicle API
Fix backend database configuration
```

Basic commit flow:

```bash
git status
git add .
git commit -m "Add vehicle CRUD endpoints"
```

## Pushing a Branch

First push for a new branch:

```bash
git push -u origin task/3/backend-vehicle-crud
```

The `-u` option connects the local branch to the remote branch. After that, future pushes can use:

```bash
git push
```

## Pulling Latest Changes

Before starting new work, update the local branch:

```bash
git pull
```

## Recommended Development Order

The recommended build order is:

1. Set up the backend project.
2. Configure the database.
3. Create the Vehicle entity.
4. Create the Vehicle repository.
5. Create the Vehicle controller.
6. Test backend endpoints.
7. Set up the frontend project.
8. Create vehicle components.
9. Connect frontend to backend API.
10. Add styling and user feedback.
11. Add maintenance records.
12. Add reminders.

## Pull Requests

When a feature branch is complete:

1. Push the branch to GitHub.
2. Open a pull request.
3. Review the changed files.
4. Merge the branch into main.
5. Delete the feature branch after merging.

## Good Commit Practices

Good commits should be:

- Small enough to understand
- Focused on one change
- Clearly named
- Easy to review

Avoid commit messages like:

```text
fix stuff
changes
update
final
```

Use descriptive messages instead:

```text
Fix vehicle update endpoint
Add database configuration
Create reusable vehicle form
```

## Development Standards

The project should follow these standards:

- Use meaningful variable and method names.
- Keep frontend components focused.
- Keep backend controllers clean.
- Move business logic into services when needed.
- Avoid committing generated files or local environment files.
- Keep documentation updated as features change.