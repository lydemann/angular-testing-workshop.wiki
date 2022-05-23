In this exercise, we will test NgRx in the todo app.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/exercise-3`

# Exercise

## Testing reducer

- [ ] Create the test for "should add new todo to todo list" in `todo-list.reducer.spec.ts`

<details><summary>Solution</summary><blockquote>

```
		it('should add new todo to todo list', () => {
			const newTodo = new TodoItem('new todo', 'this is new');
			const addTodoItemsAction = TodoListActions.addTodoItemReponse({
				todoItem: newTodo,
			});
			const newState = todoListReducer(state, addTodoItemsAction);

			expect(newState.ids.length).toBe(1);
			expect(newState.entities[newTodo.id]).toEqual(newTodo);
		});
```

</blockquote></details>

## Testing selector

- [ ] Create the test for "should return the completed todos" in `todo-list.selector.spec.ts`

<details><summary>Solution</summary><blockquote>

```
	describe('selectCompletedTodos', () => {
		it('should return the completed todos', () => {
			const todos = [
				{ ...new TodoItem('todo1', 'todo1'), completed: true } as TodoItem,
				{ ...new TodoItem('todo2', 'todo2'), completed: false } as TodoItem,
			];

			expect(selectCompletedTodos.projector(todos)).toEqual(
				todos.filter(todo => todo.completed),
			);
		});
	});
```

</blockquote></details>

## Testing effect

- [ ] Create the test for "should get todo list" in `todo-list.effects.spec.ts`

Tip: Use marbles testing to trigger the action and define the expected stream

<details><summary>Solution</summary><blockquote>

```
describe('saveTodoItemRequest', () => {
		it('should get todo list', () => {
			const todoList: TodoItem[] = [{ title: '', id: '1', description: '' }];
			const action = TodoListActions.getTodoListRequest();
			const outcome = TodoListActions.getTodoListResponse({ todoList });

			actions = hot('-a', { a: action });
			const response = cold('-a|', { a: todoList });
			todoListResourcesStub.getTodos.andReturn(response);

			const expected = cold('--b', { b: outcome });
			expect(effects.getTodoListRequest$).toBeObservable(expected);
		});
...
})
```

</blockquote></details>

# Self-check

- [ ] Make sure the tests are green then running `nx test shared-domain`