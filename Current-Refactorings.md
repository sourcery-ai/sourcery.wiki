These are the refactorings currently available in Sourcery. If you hover over a Sourcery refactoring proposal in your IDE or look at a Sourcery comment in GitHub you can see the Sourcery Refactoring ID for all of the refactorings being proposed in that change. If you want to disable any of the refactorings in a specific function add in the comment #sourcery-skip followed by the refactoring id or to skip it across your whole project add it into the refactor skips section of your [Sourcery config file
](https://github.com/sourcery-ai/sourcery/wiki/Sourcery-configuration#ignore).

If you have any questions about any of these refactorings or have suggestions for new refactorings please [reach out to us](mailto: hello@sourcery.ai).

 **<a name="aug-assign"></a>Augmented assign** <br>
 _Sourcery refactoring id:_ `aug-assign` <br>
 _Description:_ Replaces assignments with augmented assignments

 **<a name="assign-if-exp"></a>Assign if expression** <br>
 _Sourcery refactoring id:_ `assign-if-exp` <br>
 _Description:_ Replaces multiple if or else statements with an if expression

 **<a name="bin-op-identity"></a>Binary operator identity** <br>
 _Sourcery refactoring:_ `bin-op-identity` <br>
 _Description:_ Replaces binary ops between a value and itself with known identities:
  - `x | x` => `x`
  - `x & x` => `x`
  - `x ^ x` => `0`
  - `x - x` => `0`
  - `x / x` => `1`
  - `x // x` => `1`
  - `x % x` => `0`

 **Boolean if expression identity** <br>
 _Sourcery refactoring id:_ `boolean-if-exp-identity` <br>
 _Description:_ Simplifies boolean if expressions by removing unnecessary explicit references to True or False states

 **Collection to comprehension**<br>
 _Sourcery refactoring id:_ `collection-builtin-to-comprehension` <br>
 _Description:_
Calling function accepts any iterable for a generator can be passed directly instead of a list comprehension

 **Comprehension to generator** <br>
 _Sourcery refactoring id:_ `comprehension-to-generator` <br>
 _Description:_ Replaces comprehensions with generators

 **Convert any to in** <br>
 _Sourcery refactoring id:_ `convert-any-to-in` <br>
 _Description:_ Converts any() functions to simpler in statements 

 **Convert to enumerate** <br>
 _Sourcery refactoring id:_ `convert-to-enumerate` <br>
 _Description:_ Replaces iterative counters with enumerate functions

 **Default get** <br>
 _Sourcery refactoring id:_ `default-get` <br>
 _Description:_ Replaces conditional looks to retrieve a value from a dictionary with the get method

 **Del comprehension** <br>
 _Sourcery refactoring id:_ `del-comprehension` <br>
 _Description:_ Replaces cases where deletions are made via loops with comprehensions

 **De Morgan Identity** <br>
 _Sourcery refactoring id:_ `de-morgan` <br>
 _Description:_ Simplifies conditional logic using De Morgan's Identity

 **Dictionary comprehension** <br>
 _Sourcery refactoring id:_ `dict-comprehension` <br>
 _Description:_ Replaces dictionaries created with loops with dictionary comprehensions

 **Dictionary literal** <br>
 _Sourcery refactoring id:_ `dict-literal` <br>
 _Description:_ Replaces dictionaries created with 'dict()' with '{}'

 **Ensure file closed** <br>
 _Sourcery refactoring id:_ `ensure-file-closed` <br>
 _Description:_ Replaces explicit file open, file close cases with 'while open' to ensure that the file will close

 **Extract duplicate method** <br>
 _Sourcery refactoring id:_ `extract-duplicate-method` <br>
 _Description:_ Identifies duplicate sections of code in a function and extracts these into their own method <br>
 **Requires Sourcery Pro**

 **Extract method** <br>
 _Sourcery refactoring id:_ `extract-method` <br>
 _Description:_ Extracts complex pieces of functions into their own methods

 **Flip comparison** <br>
 _Sourcery refactoring id:_ `flip-comparison` <br>
 _Description:_ Moves variables from the right side to the left side of comparisons

 **Guard** <br>
 _Sourcery refactoring id:_ `guard` <br>
 _Description:_ Adds in guard clause to a conditional

 **Hoist if out of if** <br>
 _Sourcery refactoring id:_ `hoist-if-from-if` <br>
 _Description:_ Moves if statements that occur in all cases of an if statement outside of the conditional

 **Hoist loops out of if** <br>
 _Sourcery refactoring id:_ `hoist-loop-from-if` <br>
 _Description:_ Moves loops that occur in all cases of an if statement outside of the conditional

 **Hoist statements out of if** <br>
 _Sourcery refactoring id:_ `hoist-statement-from-if` <br>
 _Description:_ Moves statements that occur in all cases of an if statement outside of the conditional

 **Hoist statement out of loop** <br>
 _Sourcery refctoring id:_ `hoist-statement-from-loop` <br>
 _Description:_ Moves statements that are constant across all cases of a loop outside of the loop

 **Inline immediately returned variables** <br>
 _Sourcery refactoring id:_ `inline-immediately-returned-variable` <br>
 _Description:_ Moves a variable inline to a return in the case when the variable being declared is immediately returned without being otherwise used or manipulated

 **Index range replacement** <br>
 _Sourcery refactoring id:_ `for-index-replacement` <br>
 _Description:_ Replace item lookups in loops using the index with direct reference to the items

 **Invert any & all** <br>
 _Sourcery refactoring id:_ `invert-any-all` <br>
 _Description:_ Switches not any or not all statements to all or any statements respectively

 **Invert any & all in body** <br>
 _Sourcery refactoring id:_ `invert-any-all-body` <br>
 _Description:_ Switches  any or all statements to not all or not any statements respectively when there is a not in the body of the initial statements

 **Last if statement guard** <br>
 _Sourcery refactoring id:_ `last-if-guard` <br>
 _Description:_ Convert the final conditional into a guard clause

 **Lift duplicated conditional** <br>
 _Sourcery refactoring id:_ `lift-duplicated-conditional` <br>
 _Description:_ Lift an if statement out of another if statement when they both have the same condition

 **List comprehension** <br>
 _Sourcery refactoring id:_ `list-comprehension` <br>
 _Description:_ Replaces lists created with loops with list comprehensions

 **List literal** <br>
 _Sourcery refactoring id:_ `list-literal` <br>
 _Description:_ Replaces lists created with 'list()' with '[]'

**Merge comparisons** <br>
 _Sourcery refactoring id:_ `merge-comparisons` <br>
 _Description:_ Consolidates multiple comparisons into a single comparison

 **Merge dictionary assign** <br>
 _Sourcery refactoring id:_ `merge-dict-assign` <br>
 _Description:_ Merges the creation of a dictionary and immediately adding items to it when an empty dictionary is created and items are immediately added

 **Merge duplicate blocks** <br>
 _Sourcery refactoring id:_ `merge-duplicate-blocks` <br>
 _Description:_ Restructure conditional to remove duplicate blocks of code within the conditional

 **Merge is instance** <br>
 _Sourcery refactoring id:_ `merge-is-instance` <br>
 _Description:_ Combines together multiple isisntance functions

 **Merge list append** <br>
 _Sourcery refactoring id:_ `merge-list-append` <br>
 _Description:_ Merges the creation of a list and appending items to it when an empty list is created and items are immediately added via an append

 **Merge list extend** <br>
 _Sourcery refactoring id:_ `merge-list-extend` <br>
 _Description:_ Merges the creation of a list and extending to add items to it when an empty list is created and items are immediately added via an extend

 **Merge nested if statements** <br>
 _Sourcery refactoring id:_ `merge-nested-ifs` <br>
 _Description:_ Merges together multiple nested if conditions into one

 **Merge repeated ifs** <br>
 _Sourcery refactoring id:_ `merge-repeated-ifs` <br>
 _Description:_ Merges together the interior contents of if statements with identical conditions

 **Merge set add** <br>
 _Sourcery refactoring id:_ `merge-set-add` <br>
 _Description:_ Merges the creation of a set and immediately adding items to it when an empty set is created and items are immediately added

 **Min/max identity** <br>
 _Sourcery refactoring id:_ `min-max-identity` <br>
 _Description:_ Replaces duplicate conditionals looking for the minimum or maximum value of multiple variables with a min or max function

 **Move assign** <br>
 _Sourcery refactoring id:_ `move-assign` <br>
 _Description:_ Moves assignment of variables closer to their usage

 **None compare** <br>
 _Sourcery refactoring id:_ `none-compare` <br>
 _Description:_ Replaces '==' in comparisons for none values with 'is'

 **Order statements** <br>
 _Sourcery refactoring id:_ `order-statements` <br>
 _Description:_ Reorders statements within a function so that variables are used as close to their declaration as possible

 **Or if experession identity** <br>
 _Sourcery refactoring id:_ `or-if-exp-identity` <br>
 _Description:_ Replaces conditionals with identity checks with an if expression using or

 **Remove dictionary keys** <br>
 _Sourcery refactoring id:_ `remove-dict-keys` <br>
 _Description:_ Removes '.keys()' from any 'in dictionary' statements

 **Remove pass from body** <br>
 _Sourcery refactoring id:_ `remove-pass-body` <br>
 **Description:** Removes unnecessary passes from the body of a conditional

 **Remove pass from elif** <br>
 _Sourcery refactoring id:_ `remove-pass-elif` <br>
 _Description:_ Removes unnecessary passes from the elif section of a conditional

 **Remove redundant exception handlers** <br>
 _Sourcery refactoring id:_ `remove-redundant-except-handler` <br>
 _Description:_ Removes exception handlers for exceptions previously covered in the function

 **Remove redundant if statements** <br>
 _Sourcery refactoring id:_ `remove-redundant-if` <br>
 _Description:_ Removes if statements where the conditional is always valid

 **Remove redundant pass** <br>
 _Sourcery refactoring id:_ `remove-redundant-pass` <br>
 _Description:_ Removes passes from functions with other components or where the pass would never be read

 **Remove unreachable code** <br>
 _Sourcery refactoring id:_ `remove-unreachable-code` <br>
 _Description:_ Removes code that will never be executed in a function

 **Remove zero from range** <br>
 _Sourcery refactoring id:_ `remove-zero-from-range` <br>
 _Description:_ Removes unnecessary explicit definitions of 0 from ranges

 **Replace index with underscore** <br>
 _Sourcery refactoring id:_ `for-index-underscore` <br>
 _Description:_ Replaces a named index in a for loop with an underscore

**Replace while with for** <br>
 _Sourcery refactoring id:_ `while-to-for` <br>
 _Description:_ Replaces while loops with a counter to a for for loop 

 **Return identity** <br>
 _Sourcery refactoring id:_ `return-identity` <br>
 _Description:_ Removes unnecessary explicit calls to return True or False 

 **Set comprehension** <br>
 _Sourcery refactoring id:_ `set-comprehension` <br>
 _Description:_ Replaces sets created with loops with set comprehensions

 **Simplify boolean comparison** <br>
 _Sourcery refactoring id:_  `simplify-boolean-comparison` <br>
 _Description:_ Removes unnecessarily verbose boolean comparisons

 **Simplify generator** <br>
 _Sourcery refactoring id:_ `simplify-generator` <br>
 _Description:_ A identify generator `(a for a in coll)` can be replaced directly with the collection `coll`

 **Simplify length comparison** <br>
 _Sourcery refactoring id:_ `simplify-len-comparison` <br>
 _Description:_ Removes unnecessarily verbose length comparisons

 **Simplify negative index** <br>
 _Sourcery refactoring id:_ `simplify-negative-index` <br>
 _Description:_ Replaces `a[len(a)-1]` with negative index lookup `a[-1]`

 **Simplify numeric comparison** <br>
 _Sourcery refactoring id:_ `simplify-numeric-comparison` <br>
 _Description:_ Consolidates any mathematical operations in a numeric comparison so there is a direct comparison of variable to number

 **Split or ifs** <br>
 _Sourcery refactoring id:_ `split-or-ifs` <br>
 _Description:_ Splits out conditions combined with an or in an if statement into their own if statement. N.B. This often makes the code worse but can be an intermediate step that enables other refactorings.

 **Square identity** <br>
 _Sourcery refactoring id:_ `square-identity` <br>
 _Description:_ Replaces cases of a variable being multiplied by itself with squaring that variable 

 **Sum comprehension** <br>
 _Sourcery refactoring id:_ `sum-comprehension` <br>
 _Description:_ Replaces summed values created with loops with sum comprehensions

 **Swap if & else branches** <br>
 _Sourcery refactoring id:_ `swap-if-else-branches` <br>
 _Description:_ Swamps if and else branches of conditional sections of a function to reduce complexity

 **Swap nested ifs** <br>
 _Sourcery refactoring id:_ `swap-nested-ifs` <br>
 _Description:_ Swaps the order of nested if statements to reduce the complexity of a function

 **Switch** <br>
 _Sourcery refactoring id:_ `switch` <br>
 _Description:_ Switches the order of multi-step conditionals to minimise complexity

 **Use assigned variable** <br>
 _Sourcery refactoring id:_ `use-assigned-variable` <br>
 _Description:_ Uses a variable that was previously defined in the function instead of repeating what was defined in the variable

 **Use any** <br>
 _Sourcery refactoring id:_ `use-any` <br>
 _Description:_ Replaces conditional checks if an item exists in a list with the any function

 **Use count** <br>
 _Sourcery refactoring id:_ `use-count` <br>
 _Description:_ Replaces 'sum()' functions in conditionals with 'count()' functions where appropriate

 **Use dictionary items** <br>
 _Sourcery refactoring id:_ `use-dict-items` <br>
 _Description:_ Use `dictionary.items()` in for loop to access both key and value at same time

 **Use len()** <br>
 _Sourcery refactoring id:_ `use-len` <br>
 _Description:_ Replaces 'sum()' functions in conditionals with 'len' functions where appropriate

 **<a name="yield-from"></a>Yield from** <br>
 _Sourcery refactoring id:_ `yield-from` <br>
 _Description:_ Replaces yields as part of for loops with a "yield from"

