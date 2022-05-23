In this exercise, we are going to implement integration tests for the todo app.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/exercise-4`

# Exercise

We will cover integration tests for the different use cases of the todo app.

## Create todo item

- [ ] In `todo.po.ts`, implement the test `createTodoItem` for the test "should create todo item"

<details><summary>Solution</summary><blockquote>

```
	public static createTodoItem() {
		cy.get('[data-test=todo-title]').type('Some name');
		cy.get('[data-test=todo-description]').type('Some description');
		cy.get('[data-test=todo-duedate]').type('2019-10-10');

		cy.get('[data-test=create-todo-submit]').click();

		cy.get('[data-test=todo-item]').should('have.length', 6);
	}
```

</blockquote></details>

## Edit todo item

- [ ] In `todo.po.ts`, implement the test `editTodoItem` for the test "should edit todo item"

<details><summary>Solution</summary><blockquote>

```
	static editTodoItem() {
		cy.get('[data-test=todo-item]').should('have.length', 5);
		cy.get('[data-test=todo-item]')
			.first()
			.shadow()
			.find('[data-test=edit-button]')
			.click();
		cy.get('[data-test=todo-title]').clear().type('Edited name');
		cy.get('[data-test=todo-description]').clear().type('Some description');
		cy.get('[data-test=todo-duedate]').clear().type('2019-10-10');
		cy.get('[data-test=create-todo-submit]').click();

		cy.get('[data-test=todo-item]').should('have.length', 5);
	}
```
</blockquote></details>

## Delete todo item

- [ ] In `todo.po.ts`, implement the test `deleteTodoItem` for the test "should delete todo item"

<details><summary>Solution</summary><blockquote>

```
	static deleteTodoItem() {
		cy.get('[data-test=todo-item]').should('have.length', 5);
		cy.get('[data-test=todo-item]')
			.first()
			.shadow()
			.find('[data-test=delete-button]')
			.click();
		cy.get('[data-test=todo-item]').should('have.length', 4);
		cy.contains(todoList[0].title).should('not.exist');
	}
```

</blockquote></details>

# Self-check

- [ ] Run the integration tests with `nx e2e todo-app-e2e`