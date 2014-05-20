## Standard answer tests

### expr_creates_var

Tests if the e$expr creates one new variable (of correct name if given.) If so, returns TRUE.

### expr_identical_to

Test that the user has entered an expression identical to that given as the first argument.

### expr_is_a

Returns TRUE if e$expr is of the given class.

### expr_uses_func

Returns TRUE if the e$expr uses the function whose name is given as the first argument.

### func_of_newvar_equals

Tests the result of a computation such as mean(newVar) applied to a specific variable created in a previous question and saved as e$newVar.

### omnitest

Test for a correct expression, a correct value, or both.

### val_has_length

Test the the length of e$val is that given by the first argument.

### val_matches

Returns TRUE if as.character(e$val) matches the regular expression given as the first argument.

### var_is_a

Returns TRUE if a variable of the given name exists in the global environment and is of the given class.

## Custom answer tests