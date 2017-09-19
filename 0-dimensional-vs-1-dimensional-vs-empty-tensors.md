Behavior for `m_resize_`, `m_view`, `m_expand` (if expand operated as in NumPy)

With only {}, {0}:

| Function      | {} -> {0} | {0} -> {} | {} -> {}  | {0} -> {0} |
| ------------- | -------- | ---------- | --------- | ---------- |
| m_resize_     | {0}       | {}        | {}        | {0}        |
| m_view        | X         | X         | {}        | {0}        |
| m_expand      | {0}       | X         | {}        | {0}        |

With {1}:

| Function      | {} -> {1}     | {1} -> {} | {0} -> {1} | {1} -> {0} |
| ------------- | ------------- | --------- | ---------- | ---------- |
| m_resize_     | {1}           | {}        | {1}        | {0}        | 
| m_view        | {1}           | {}        | X          | X          |
| m_expand      | {1}           | X         | X          | {0}        |

With {2}:

| Function      | {} -> {2}     | {2} -> {} | {0} -> {2} | {2} -> {0} |
| ------------- | ------------- | --------- | ---------- | ---------- |
| m_resize_     | {2}           | {}        | {2}        | {0}        |
| m_view        | X             | X         | X          | X          |
| m_expand      | {2}           | X         | X          | X          |

**Explanation**<br>
`m_resize_` always works and is always the size of the RHS<br>
`m_view` works if the number of elements remains the same (note: number of dimensions don't matter)<br>
`m_expand` follows these rules:
> When operating on two arrays, NumPy compares their shapes element-wise. It starts with the trailing
> dimensions, and works its way forward. Two dimensions are compatible when<br>
> they are equal, or<br>
> one of them is 1<br>