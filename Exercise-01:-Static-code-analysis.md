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
		"pre-push": "",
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

`.eslintrc.json`:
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

Note, that you have to install the plugins mentioned in the config for it to work.

## Prettier

Prettier isn't exactly static code analysis but it is helpful for automatic code formating in your repository.

Install prettier:

`npm i prettier -D`


We can create a prettier config as:
`.prettierrc`
```
{
	"printWidth": 80,
	"tabWidth": 2,
	"useTabs": true,
	"semi": true,
	"singleQuote": true,
	"trailingComma": "all",
	"bracketSpacing": true,
	"arrowParens": "avoid",
	"jsxSingleQuote": true,
	"endOfLine": "lf"
}
```

## Stylelint

Stylelint is for enforcing design principles for css/scss files.

You can install style lint with the command:

```
npm i -D stylelint stylelint-config-prettier stylelint-config-standard stylelint-scss
```

Also, includes some helpful plugins.

You then create a `.stylelintrc.json` file:

.stylelintrc.json
```
{
	"extends": ["stylelint-config-standard", "stylelint-config-prettier"],
	"plugins": ["stylelint-scss"],
	"ignoreFiles": ["libs/**/_normalize.scss"],
	"rules": {
		"color-named": [
			"never",
			{
				"ignore": ["inside-function"]
			}
		],
		"selector-pseudo-element-no-unknown": [
			true,
			{
				"ignorePseudoElements": ["ng-deep"]
			}
		],
		"at-rule-no-unknown": [
			true,
			{
				"ignoreAtRules": [
					"for",
					"if",
					"else",
					"each",
					"function",
					"return",
					"extend",
					"include",
					"mixin"
				]
			}
		],
		"color-hex-length": null,
		"max-nesting-depth": [
			3,
			{
				"ignoreAtRules": ["include"]
			}
		],
		"property-no-vendor-prefix": true,
		"selector-max-id": 0,
		"selector-type-no-unknown": [
			true,
			{
				"ignore": ["custom-elements"]
			}
		],
		"value-no-vendor-prefix": true
	}
}


```

## post-npm-install

Post merge npm install is hooked up to the post-merge git hook with Husky.

We already set it up in the `.huskyrc` file so we just need:

`npm i -D post-npm-install`

# Self-check

Make an arbitrary change in a `.ts`and `.scss` file, make a git commit and see that it gets formatted.



