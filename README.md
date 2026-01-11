# DSA-topic--List
DSA with python - list

List is a built in array which can store elements of different data types.
It is an ordered collection of items, that is element are stored in the same order as they were inserted into the list.
List stores refrences(address) to the elements rather than storing the actual data itself.
Items are accused using their position.
Can store multipple data types(int,str,booleans...).

1. Creating list with repeated elements:
   a=[2]*5
   b=[0]*7
   print(a)
   print(b)
   
output : a=[2,2,2,2,2]
         b=[0,0,0,0,0,0,0]
2. Assessing the list elements:
   position 0 - gives the first element.
   position -1 - gives the last element.
   print(a[1:4]) -- output: gives element from 1-3

3. Adding element to the list:
   1.append(): Adds an element at the end of the list.
   2.insert(): Adds an element at the specific position.
   3.extend(): Adds multiple elements to the end of the list.
   4.clear(): remove all items

4.Removing elements from the list:
  1.remove(): remove the fist occarance of tan element.
  2.pop(): removes the element at a specific index or the last element if no index is specified.
  3.del_statement: deletes an element at a specified index.

5.Nested list:
  A list within a list. 
  It is useful for representing matrices or tables.
  matrix=[[1,2,3]
          [4,5,6]
          [7,8,9]]
  print (matrix[1][2])
  output:6

6. List comprehension:
   It is a concise way to create lists using a single line of code.
   It is useful for applying an operation or filter to items in a iterable sych as list or range.
Squares=[x**2 for x in range (1,6)]
print(Squares)

output: [1,4,9,16,25]

for x in range (1,6): loops through each number from 1-5(excluding 6).
   
