Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-0

Next, we are setting up static code analysis to automatically run on git commits using Husky (git hooks).

# Exercise

```
npm install husky -D
```

Create a file called `.huskyrc`:
```
{
	"hooks": {
		"commit-msg": "commitlint --config commitlint.config.js -E HUSKY_GIT_PARAMS",
		"pre-commit": "lint-staged",
		"pre-push": "npm run test:pr",
		"post-merge": "post-npm-install"
	}
}
```

