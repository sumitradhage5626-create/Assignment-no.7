# Assignment-no.7

# 1. Creating a tuple
tuple1 = (10, 20, 30)
tuple2 = (40, 50)
print("Tuple 1:", tuple1)
print("Tuple 2:", tuple2)

# 2. Length of a tuple
print("Length of Tuple 1:", len(tuple1))

# 3. Concatenation (+)
combined_tuple = tuple1 + tuple2
print("Concatenated Tuple:", combined_tuple)

# 4. Repetition (*)
repeated_tuple = tuple2 * 3
print("Repeated Tuple (Tuple 2 * 3):", repeated_tuple)


output 


Tuple 1: (10, 20, 30)
Tuple 2: (40, 50)
Length of Tuple 1: 3
Concatenated Tuple: (10, 20, 30, 40, 50)
Repeated Tuple (Tuple 2 * 3): (40, 50, 40, 50, 40, 50)




my_tuple = ('P', 'Y', 'T', 'H', 'O', 'N')
print("Given Tuple:", my_tuple)

# 1. Positive Indexing
print("\n--- Indexing ---")
print("Element at index 0:", my_tuple[0])
print("Element at index 3:", my_tuple[3])

# 2. Negative Indexing
print("\n--- Negative Indexing ---")
print("Last element (index -1):", my_tuple[-1])
print("Third from last (index -3):", my_tuple[-3])

# 3. Slicing
print("\n--- Slicing ---")
print("Elements from index 1 to 4:", my_tuple[1:5])
print("First 3 elements:", my_tuple[:3])
print("Tuple reversed:", my_tuple[::-1])

# 4. Iteration
print("\n--- Iterating through the tuple ---")
for char in my_tuple:
    print(char, end=" ")
print()  # For new




output 




Given Tuple: ('P', 'Y', 'T', 'H', 'O', 'N')

--- Indexing ---
Element at index 0: P
Element at index 3: H

--- Negative Indexing ---
Last element (index -1): N
Third from last (index -3): H

--- Slicing ---
Elements from index 1 to 4: ('Y', 'T', 'H', 'O')
First 3 elements: ('P', 'Y', 'T')
Tuple reversed: ('N', 'O', 'H', 'T', 'Y', 'P')

--- Iterating through the tuple ---
P Y T H O N




# Create a sample tuple
test_tuple = (1, 2, 3, 4, 5)
print("Original Tuple:", test_tuple)

# 1. Demonstrating Immutability
print("\nTrying to modify the element at index 1 (changing 2 to 99)...")
try:
    test_tuple[1] = 99
except TypeError as error:
    print(f"Error caught successfully! Tuples are immutable: {error}")

# 2. Demonstrating Tuple Deletion
print("\nDeleting the entire tuple using 'del'...")
del test_tuple

# Verifying deletion
try:
    print(test_tuple)
except NameError:
    print("Success: 'test_tuple' no longer exists in memory.")




output 



Original Tuple: (1, 2, 3, 4, 5)

Trying to modify the element at index 1 (changing 2 to 99)...
Error caught successfully! Tuples are immutable: 'tuple' object does not support item assignment

Deleting the entire tuple using 'del'...
Success: 'test_tuple' no longer exists in memory.




# A given list sequence to convert into a tuple
sample_sequence = [14, 52, 6, 89, 23, 41]
print("Original Sequence (List):", sample_sequence)

# 1. Using tuple() constructor to convert a sequence
converted_tuple = tuple(sample_sequence)
print("Converted Tuple:", converted_tuple)

# 2. Using len()
print("Length of the tuple:", len(converted_tuple))

# 3. Using max()
print("Maximum value in the tuple:", max(converted_tuple))

# 4. Using min()
print("Minimum value in the tuple:", min(converted_tuple



output 



Original Sequence (List): [14, 52, 6, 89, 23, 41]
Converted Tuple: (14, 52, 6, 89, 23, 41)
Length of the tuple: 6
Maximum value in the tuple: 89
Minimum value in the tuple: 6