# FDE Training

This repository holds the code you write during the Brilworks Forward Deployed Engineer training.

Lessons, exercises and feedback are on the training site: https://brilworks-fde.vercel.app/

When a module asks you to create a repository for the project, use this one.

## Where your code goes

Create each folder when you first need it.

| Folder | What goes in it | Modules |
|---|---|---|
| `exercises/module-01`, `exercises/module-02` and so on | Practice exercises you do outside the built-in editor | All |
| `backend` | Ticket API. It starts small and grows into the HelpDesk backend, including the AI features. | 1, 3 to 8 |
| `web` | HelpDesk website | 2 to 8 |
| `ml` | Data preparation and model training for the ticket category predictor | 5 |
| `mobile` | HelpDesk mobile app | 9 and 10 |
| `docs` | Runbook, threat model, security report and other documents | 4 to 11 |
| `final-project` | Your customer project, with its own README | 12 and 13 |

## How to work

Never push straight to `main`. Every change goes through a pull request.

1. Get the latest code and create a branch:

   ```bash
   git switch main
   git pull
   git switch -c module-01/ticket-api
   ```

2. Make small commits. Each message says what changed, for example `Return 404 when a ticket is missing`.
3. Push your branch:

   ```bash
   git push -u origin module-01/ticket-api
   ```

4. Open a pull request on GitHub. Use these headings in the description:
   - **What I built**
   - **How to run and test it**
   - **What I am unsure about**
5. Ask your mentor for a review. Fix the comments on the same branch.
6. Merge after your mentor approves.

## How to submit a module

1. Open the module on the training site and go to **Check and submit**.
2. Paste the link to your pull request in **Repository link**. If the module has more than one, paste the main one and add the others in the notes.
3. Add the live link if the module asks you to deploy.
4. Submit for review.

## Before you open a pull request

- [ ] The code runs on a fresh copy, using only the steps in this README
- [ ] The tests pass, if the module has tests
- [ ] There are no passwords, keys, `.env` files or customer data in any commit
- [ ] There is no `node_modules`, `.venv` or build output in the commit
- [ ] I can explain every line to my mentor

## Keep secrets out

- Add a `.gitignore` before your first code commit, and list `.env` in it.
- Put real values in `.env`. Commit a `.env.example` that has the names only.
- Use made-up data. Never use real customer data without approval.
- If you commit a secret by mistake, tell your mentor straight away and replace the key. Deleting the file is not enough, because Git keeps the history.

## How to run the project

Fill this in as you build, and keep it up to date. Another person must be able to run your project using only this section.

### Backend

- What you need installed:
- Setup:
- Start:
- Run the tests:
- Live link:

### Website

- Setup:
- Start:
- Run the tests:
- Live link:

### Mobile app

- Setup:
- Start on a phone:
- Run the tests:

## Settings

List every environment variable here. Never write its real value.

| Name | What it is for | Where to get it |
|---|---|---|
| | | |

## Stuck?

Read the full error and try to make it happen again with the smallest possible example. Then ask your mentor. Say what you tried, what you expected and what happened.
