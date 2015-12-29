### [v.1.0.7][8]

* Drawable rect is only updated if it has meaningful dimensions.
* Fixes drawable scaling under certain circumstances.
* Fixes outdated drawable bounds in `RandomTransitionGenerator`.

### [v.1.0.6][7]

* No more crashes due to aspect ratio incompatibility in transitions.

### [v1.0.5][6]

* Fixes a precision bug by adding a tolerance when comparing two rectangles with roughly the same aspect ratios.

### [v1.0.4][5]

* Fixes crash when a TransitionGenerator is set;
* Fixes crash when the view is resized at runtime;
* Minor changes to the sample app.

### [v1.0.3][4]

* Fixes crash when an image is set after view is measured;
* New icon for the sample app;
* Minor fixes.

### [v1.0.2][3]

* Fixes bad transition generation when the drawable changes;
* Starts a new transition when the drawable or the TransitionGenerator is changed;
* Fixes crash when no drawable is set.

### [v1.0.1][2]

* Fixes float precision problem while computing rectangles for transitions.

### [v1.0][1]

* First version.


[1]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0
[2]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.1
[3]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.2
[4]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.3
[5]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.4
[6]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.5
[7]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.6
[8]: https://github.com/flavioarfaria/KenBurnsView/tree/v1.0.7