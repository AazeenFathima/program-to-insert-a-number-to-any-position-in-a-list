# program-to-insert-a-number-to-any-position-in-a-list

numbers = [3, 4, 1, 9, 6, 2, 8]
print("Original list:", numbers)

x = int(input("Enter the number to be inserted: "))
y = int(input("Enter the position (index) to insert at: "))

numbers.insert(y, x)
print("Updated list:", numbers)

"""
Sample Output:

Original list: [3, 4, 1, 9, 6, 2, 8]
Enter the number to be inserted: 10
Enter the position (index) to insert at: 3
Updated list: [3, 4, 1, 10, 9, 6, 2, 8]
"""
