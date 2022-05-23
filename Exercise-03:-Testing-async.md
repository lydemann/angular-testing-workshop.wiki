In this exercise, we implement test for async/observable scenarios

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/exercise-2`

# Exercise

We are going to do tests for the different kinds of async scenarios.

## Done callback

- [ ] Write a unit test for `should get feature flags` in the file `feature-toggle.service.spec`

The point here is to use the `done` callback to ensure the observable's `subscribe` callback has been triggered.

Tip: use the `first` RxJS operator to ensure no event handler leak.

<details><summary>Solution</summary><blockquote>

```
import { HttpClient } from '@angular/common/http';
import { of } from 'rxjs';
import { first } from 'rxjs/operators';

import { createMagicalMock, Mock } from '@todo/shared/util-test';
import { FeatureToggleService } from './feature-toggle.service';

describe('FeatureToggleService', () => {
	let service: FeatureToggleService;
	let httpService: Mock<HttpClient>;

	beforeEach(() => {
		httpService = createMagicalMock(HttpClient);
		service = new FeatureToggleService(httpService);
	});

	describe('getFeatureFlags', () => {
		it('should get feature flags', done => {
			httpService.get.and.returnValue(of({ 'completed-todos': true }));

			service
				.getFeatureFlags('someId')
				.pipe(first())
				.subscribe(_ => {
					const res = service.hasFlags('completed-todos');
					expect(res).toBe(true);
					done();
				});
		});
	});
});
```

</blockquote></details>

## waitForAsync

Wait for async is being used internally just by using `Spectator`'s component test factory to set up a component but we can use it + `fixture.whenStable` to ensure todo items are set in the dom before we click delete.

Usually, it will not be used in test cases, as we rather want to avoid async altogether and resolve to fakeAsync.

## Fake async

In `spinner.component` there is some logic to show a refresh tip after a certain threshold the spinner has been showing (possible infinite spinner).

- [ ] Write a test to cover "should show show refresh tip after spinner time threshold" using `fakeAsync`

<details><summary>Solution</summary><blockquote>

```
import { fakeAsync, tick } from '@angular/core/testing';
import { Spectator, createComponentFactory } from '@ngneat/spectator';
import { SpinnerComponent } from './spinner.component';

describe('SpinnerComponent', () => {
	let spectator: Spectator<SpinnerComponent>;
	const createComponent = createComponentFactory(SpinnerComponent);

	it('should show show refresh tip after spinner time threshold', fakeAsync(() => {
		spectator = createComponent();

		tick(spectator.component.spinnerTimeThreshold);
		spectator.detectChanges();

		expect(spectator.query('.spinner-message').innerHTML).toBe(
			spectator.component.spinnerRefreshTip,
		);
	}));
});

```

</blockquote></details>
