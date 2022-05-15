In this exercise, we implement tests for a component, service, pipe, and directive.

# Exercise

```
dfdf
d
fdf
```
## Test component



<details><summary>Solution</summary><blockquote>

```
	describe('get todo list', () => {
		it('should show three todo items', waitForAsync(() => {
			const todoListSandboxService = spectator.inject(TodoListFacadeService);
			todoListSandboxService.todoList$ = of([
				new TodoItem('1', ''),
				new TodoItem('2', ''),
				new TodoItem('3', ''),
			]);
			spectator = createComponent();

			spectator.detectChanges();

			// expect(spectator.element).toMatchInlineSnapshot();

			expect(spectator.queryAll('[data-test=todo-item]').length).toBe(3);
		}));
	});
```

</blockquote></details>



## Test service

## Test pipe

## Test directive

## Add to pre-push hook

# Self-Check

