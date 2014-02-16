# Required Attribute

Fields may be linked/required/folded according to value.  This is accomplished by passing a `required` argument similar to the following on ant given field:
```
'required' => array('layout','equals','1')
```

* The first value of the array is the field ID in which to link the field to.
* The second value is the operation to perform.
* The third value is the value to compare against.

Below is a list of possible operations.

| Keys        | Comparison Operation           |
| :-------------: |:-------------:|
| =      | $a = $b |
| equals      | $a = $b |
| !=      | $a != $b |
| not      | $a != $b |
| >      | $a > $b |
| greater      | $a > $b |
| is_larger      | $a > $b |
| >=      | $a >= $b |
| greater_equal      | $a >= $b |
| is_larger_equal      | $a >= $b |
| <      | $a < $b |
| less      | $a < $b |
| is_smaller      | $a < $b |
| <=      | $a <= $b |
| less_equal      | $a <= $b |
| is_smaller_equal      | $a <= $b |
| contains      | (strpos($a, $b) !== false) |
| doesnt_contain      | (strpos($a, $b) === false) |
| not_contain      | (strpos($a, $b) === false) |
| is_empty_or      | if (empty($value1) || $value1 == $value2) |
| not_empty_and      | if (!empty($value1) && $value1 != $value2) |

## Caveats.
The following are outstanding issues with the `required` argument.  These will be addressed in a future Redux release.

* Nested require arguments will not fold properly.
* Only one required case per field is permitted.