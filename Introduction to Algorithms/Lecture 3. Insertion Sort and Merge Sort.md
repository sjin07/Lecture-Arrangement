# Sorting Problem

Input: A sequence of n numbers: $\left<a_1,a_2,\dots,a_n\right>$
Output: A permutation (reordering) of the input sequence, $\left<b_1,b_2,\dots,b_n\right>$ such that $b_1\le b_2\le\cdots\le b_n$
Instance: one specific input of the problem
- *e.g. <7, 10, 4, 5, 2>*

## Insertion Sort

If we have a sorted list of $k$ items, we can insert a new item to create a sorted list of size $(k+1)$

With swapping new element with previous element is expensive; requires 3 variable assignments
```Cpp
template <typename Type>
void Insertion_Sort(Type* _array, int _n){
	for (int i = 1; i < _n; ++i){
		for (int j = i; j > 0; --j){
			if (_array[j-1] > _array[j]){
				std::swap(_array[j-1], _array[j])
			}
		}
	}
}
```

For front part of the element we want to insert is already sorted, we only find the position of new element and shift all elements bigger than it by 1
```Cpp
template <typename Type>
void Insertion_Sort(Type* _array, int _n){
	for (int i = 1; i < _n; ++i){
		Type tar = _array[i];
		for (int j = i; j > 0; --j){
			if (_array[j-1] > tar){
				_array[j] = _array[j - 1];
			} else{
				_array[j] = tmp;
				break;
			}
		}
		
		if (_array[0] > tmp){
			_array[0] = tmp;
		}
	}
}
```
- This reduces variable assignments by a factor of 3
- Speeds up the algorithm by a factor of two

## Merge Sort

Merge sort is **Divide and conquer** algorithm
- If the list is of size 1, we are done
- Otherwise:
	- Divide an unsorted list into two sub-lists,
	- Sort each sub-list recursively using merge sort,
	- Merge the two sorted sub-lists into a single sorted list

**Dividing**
- If the number of element of an array is bigger than 1, divide into \[left, mid] to \[mid + 1, right]

**Merging**
- For two sorted array, use two pointers to merge them

We cannot merge two arrays in place, this algorithm requires the allocation of a new array same size of the original array

There is a method with if the size of sub-array is less than some threshold, use an algorithm like insertion sort to sort the lists
- Because function call is very slow
