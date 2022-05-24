In this exercise, we are going to write an e2e smoke test.

We also want to think about how this can be applied to our own Angular apps.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/exercise-5`

# Exercise

## Create a smoke test

- [ ] Create a simple smoke test for the todo app

## Define your top 5 use cases

- [ ] For the project you are working on, define the top 5 use cases (if nothing else worked, what would you keep alive)

## How are you going to isolate the state?

- [ ] Decide if you are gonna isolate the state using readonly E2E tests, containerized setup or pool of test users, or other method

## Implement your smoke test

You can set up Cypress either as an Nx project with:

`npm install --save-dev @nrwl/cypress`

`nx g @nrwl/cypress:cypress-project your-app-name-e2e --project=your-app-name`

Or installing Cypress manually:

https://docs.cypress.io/guides/getting-started/installing-cypress#System-requirements

- [ ] Setup Cypress for your own project and implement the smoke test

# Self-check

- [ ] Make sure the Cypress tests run in the app with: `npm run e2e:todo-app`
- [ ] Make sure you have at least a Cypress smoketest running in your own Angular project