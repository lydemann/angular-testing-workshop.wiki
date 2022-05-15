Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-0

Next, we are setting up static code analysis to automatically run on git commits using Husky (git hooks).

# Exercise

## Set up husky

We will first set up husky to run node commands on git hooks.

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

## lint-staged

We use lint-staged to run lint and formatting on staged files.
Lint-staged simply appends the file names of staged files to the provided command.

Install lint-staged:

```
npm i lint-staged -D
```
Create a file called `.lintstagedrc` containing:
```
{
	"{apps,libs}/**/*.{ts,json,md,scss,html}": [
		"prettier --write",
		"git add"
	],
	"*.ts": [
		"eslint --fix",
		"git add"
	],
	"*.scss": [
		"stylelint --fix",
		"git add"
	]
}
```

## ESLint

The actual configuration of ESLint is not that important. The main point of linting tools is to enforce that your team's design principles are obeyed and the code base stays consistent.

You can use this `.eslintrc.json` file that is using nx's eslint configuration:

```
{
	"root": true,
	"ignorePatterns": ["**/*"],
	"plugins": ["@nrwl/nx"],
	"overrides": [
		{
			"files": ["*.ts", "*.tsx", "*.js", "*.jsx"],
			"rules": {
				"@nrwl/nx/enforce-module-boundaries": [
					"error",
					{
						"enforceBuildableLibDependency": true,
						"allow": [],
						"depConstraints": [
							{
								"sourceTag": "scope:shared",
								"onlyDependOnLibsWithTags": ["scope:shared"]
							},
							{
								"sourceTag": "scope:todo-app",
								"onlyDependOnLibsWithTags": ["scope:todo-app", "scope:shared"]
							},
							{
								"sourceTag": "scope:todo-admin",
								"onlyDependOnLibsWithTags": ["scope:todo-admin", "scope:shared"]
							},
							{
								"sourceTag": "type:app",
								"onlyDependOnLibsWithTags": [
									"type:feature",
									"type:shell",
									"type:api",
									"scope:shared"
								]
							},
							{
								"sourceTag": "type:feature",
								"onlyDependOnLibsWithTags": [
									"type:ui",
									"type:domain",
									"type:util",
									"type:api",
									"scope:shared"
								]
							},
							{
								"sourceTag": "type:api",
								"onlyDependOnLibsWithTags": [
									"type:ui",
									"type:domain",
									"type:util"
								]
							},
							{
								"sourceTag": "type:ui",
								"onlyDependOnLibsWithTags": ["type:domain", "type:util"]
							},
							{
								"sourceTag": "type:domain",
								"onlyDependOnLibsWithTags": ["type:domain", "type:util"]
							},
							{
								"sourceTag": "type:util",
								"onlyDependOnLibsWithTags": ["type:util"]
							}
						]
					}
				]
			}
		},
		{
			"files": ["*.ts", "*.tsx"],
			"extends": ["plugin:@nrwl/nx/typescript"],
			"rules": {}
		},
		{
			"files": ["*.ts", "*.tsx"],
			"extends": [
				"plugin:@nrwl/nx/typescript",
				"plugin:@nrwl/nx/angular",
				"plugin:@angular-eslint/template/process-inline-templates",
				"prettier"
			],
			"rules": {
				"import/order": "error"
			},
			"plugins": ["eslint-plugin-import"]
		},
		{
			"files": ["*.js", "*.jsx"],
			"extends": ["plugin:@nrwl/nx/javascript"],
			"rules": {}
		}
	]
}
```






