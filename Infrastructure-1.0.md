> Welcome! This is a short introduction to Expense Tracker API

## Preparation

1. Clone repository - [arjanvillon/expense-tracker-api](https://github.com/arjanvillon/expense-tracker-api/)
2. Start in `develop` branch and make sure base from here when working on features
3. Deploy to `production` by merging to `develop`

## Workflow
```
cd {api repository}
docker-compose up --build
# api app is now running on localhost:8000
# also run
docker-compose exec backend python manage.py makemigrations
docker-compose exec backend python manage.py collectstatic
# to create superuser
docker-compose exec backend python manage.py createsuperuser
```

## QA Process
1. Open a pull request
2. Request for code review
3. Merge branch to develop
4. Test and QA changes in develop url (to do)
5. Merge branch develop to master to deploy changes to the url


***


## Branch Naming Conventions
Feature branches should be named in the following format: `{type}-{feature-id}-{short description}`.  
  * feature/123-profile-settings
  * bugfix/216-link-not-showing
  * hotfix/121-change-link-urls
  * coldfix/464-new-tab
  * patch/168-transitions
  * release/1.0.0

> For more info about types of bugs, click [here](Patch vs Hotfix vs Coldfix vs Bugfix: Differences Explained)

## Good commit message
Credits to [Tim pope](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

Capitalized, short (50 chars or less) summary

More detailed explanatory text, if necessary.  Wrap it to about 72
characters or so.  In some contexts, the first line is treated as the
subject of an email and the rest of the text as the body.  The blank
line separating the summary from the body is critical (unless you omit
the body entirely); tools like rebase can get confused if you run the
two together.

Write your commit message in the imperative: "Fix bug" and not "Fixed bug"
or "Fixes bug."  This convention matches up with commit messages generated
by commands like git merge and git revert.

Further paragraphs come after blank lines.

- Bullet points are okay, too

- Typically a hyphen or asterisk is used for the bullet, followed by a
  single space, with blank lines in between, but conventions vary here

- Use a hanging indent

If you use an issue tracker, add a reference(s) to them at the bottom,
like so:

Resolves: #123