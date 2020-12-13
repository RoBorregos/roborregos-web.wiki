## Building
Our continuous integration system is running on [Github Actions](https://docs.github.com/en/free-pro-team@latest/actions/learn-github-actions) in the `.github/workflows/node.js.yml` [file](https://github.com/RoBorregos/roborregos-web/blob/develop/.github/workflows/node.js.yml).

Whenever there's a pull request to the develop branch, a new job is scheduled to run. An Ubuntu machine (latest version) running Node.js runs the following commands to ensure there are no styling and testing errors in the project:
* yarn install
* yarn flow
* yarn test

## Linters
For code consistency we use [ESLint](https://eslint.org/docs/user-guide/getting-started) configured with Airbnb standards, as well as [Flow](https://flow.org/en/docs/) for static type checking.

## Testing
To know more about the unit tests made for each react component check out the [RoBorregos' Web Testing Wiki Page](https://github.com/RoBorregos/roborregos-web/wiki/Testing)

If the building completes correctly and all the tests are successful, the action allows the merge to develop. 
