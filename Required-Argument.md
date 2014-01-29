# Required Attribute

You can link/require/fold fields according to value. You do this by passing a required argument similar to this on a field:
```
'required' => array('layout','equals','1')
```

* The first value is of course the field ID you want to link this field to.
* The second value is the operation you want to perform.
* The third value is the value you're comparing against.

Below you will find a list of possible operations.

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

## Some gotchyas for you.

### At this time nested require arguments do not work properly.

### At this time you can only have one required case per field.