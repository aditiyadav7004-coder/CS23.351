<div align="center">

# MODY UNIVERSITY OF SCIENCE AND TECHNOLOGY

## School of Engineering and Technology

<br>

<img width="154" height="157" alt="Mody_University_logo" src="https://github.com/user-attachments/assets/11e32514-7869-4f2d-afc9-b45171b58488" />


<br>

# DESIGN AND ANALYSIS OF ALGORITHM PROGRAMMING LAB

### LAB RECORD

<br><br>

**Student Name:** Aditi Yadav <br>
**Enrollment Number:** 240122

<br>

**Faculty Name:** Dr. P. K. Bishnoi

<br><br>

**Mody University of Science and Technology** <br>
**School of Engineering and Technology** <br>
Lakshmangarh, Rajasthan

</div>

---

<div style="page-break-after: always;"></div>

## TABLE OF CONTENTS

| Assignment | Program |
|---:|---|
| 1 | [Assignment 1 – POSITIVE, NEGATIVE OR ZERO](#assignment-01) |
| 2 | [Assignment 2 – Find the largest of three numbers using If-Else](#assignment-02) |
| 3 | [Assignment 3 – Display the day of the week using Switch/Case](#assignment-03) |
| 4 | [Assignment 4 – Simple calculator using Switch/Case](#assignment-04) |
| 5 | [Assignment 5 – Multiplication table from 1 to 10 using a loop](#assignment-05) |
| 6 | [Assignment 6 – Find the sum of all even numbers from 1 to N](#assignment-06) |
| 7 | [Assignment 7 – Reverse the digits of a number using a loop](#assignment-07) |
| 8 | [Assignment 8 – Display a pattern using nested loops](#assignment-08) |
| 9 | [Assignment 9 – Search for an element in an array using Linear Search](#assignment-09) |
| 10 | [Assignment 10 – Find the largest element in an array](#assignment-10) |
| 11 | [Assignment 11 – Find the smallest element in an array](#assignment-11) |
| 12 | [Assignment 12 – Sort an array in ascending order using Bubble Sort](#assignment-12) |
| 13 | [Assignment 13 – Sort an array in descending order](#assignment-13) |
| 14 | [Assignment 14 – Insert a new element at the end of an array](#assignment-14) |
| 15 | [Assignment 15 – Insert a new element at a specified position in an array](#assignment-15) |
| 16 | [Assignment 16 – Delete an element from a specified position in an array](#assignment-16) |
| 17 | [Assignment 17 – Delete a given value from an array by searching for it](#assignment-17) |
| 18 | [Assignment 18 – Bellman-Ford Algorithm](#assignment-18) |
| 19 | [Assignment 19 – Dijkstra's Algorithm](#assignment-19) |
| 20 | [Assignment 20 – Depth First Search (DFS)](#assignment-20) |
| 21 | [Assignment 21 – Breadth First Search (BFS)](#assignment-21) |
| 22 | [Assignment 22 – Graph Creation Using User Input](#assignment-22) |
| 23 | [Assignment 23 – Represent Given Directed Graphs](#assignment-23) |
| 24 | [Assignment 24 – Graph Representation Using Classes and Objects](#assignment-24) |
| 25 | [Assignment 25 – Fibonacci Series Using Recursion](#assignment-25) |
| 26 | [Assignment 26 – Sum of Numbers Using Recursion](#assignment-26) |
| 27 | [Assignment 27 – Factorial Using Recursion](#assignment-27) |
| 28 | [Assignment 28 – Delete Element by Value in Array](#assignment-28) |
| 29 | [Assignment 29 – Graphs](#assignment-29) |
| 30 | [Assignment 30 – Graphs 2 (Adjacency Matrix)](#assignment-30) |
| 31 | [Assignment 31 – BFS (Breadth First Search)](#assignment-31) |
| 32 | [Assignment 32 – DFS (Depth First Search)](#assignment-32) |
| 33 | [Assignment 33 – Directed Graph](#assignment-33) |
| 34 | [Assignment 34 – Weighted Graph](#assignment-34) |
| 35 | [Assignment 35 – Undirected Graph](#assignment-35) |
| 36 | [Assignment 36 – Weighted Directed Graph](#assignment-36) |
| 37 | [Assignment 37 – Weighted Undirected Graph](#assignment-37) |
| 38 | [Assignment 38 – Dijkstra Algorithm](#assignment-38) |
| 39 | [Assignment 39 – Bellman Ford Algorithm](#assignment-39) |
| 40 | [Assignment 40 – Execution Time](#assignment-40) |
| 41 | [Assignment 41 – Memory Used](#assignment-41) |

<div style="page-break-after: always;"></div>



<a id="assignment-01"></a>
## Assignment 1 - POSITIVE, NEGATIVE OR ZERO

## CODE:
```
n = int(input("Enter a number: "))

if n > 0:
    print("Positive number")
elif n < 0:
    print("Negative number")
else:
    print("Zero")

```

## OUTPUT:

<img width="412" height="265" alt="image" src="https://github.com/user-attachments/assets/26433478-9ac3-41c4-bfe1-849de811850a" />

## FLOWCHART:<img width="735" height="588" alt="image" src="https://github.com/user-attachments/assets/38275c95-530e-4cf4-a8d7-9b82d4c875e3" />



<a id="assignment-02"></a>
## Assignment 2 -Find the largest of three numbers using If-Else
## CODE:
```
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))
c = int(input("Enter third number: "))

if a >= b and a >= c:
    print("Largest number is", a)
elif b >= a and b >= c:
    print("Largest number is", b)
else:
    print("Largest number is", c)


```

## OUTPUT:

<img width="373" height="240" alt="image" src="https://github.com/user-attachments/assets/b0fb314b-00ad-4a31-a1ef-ac2535238dd3" />

## FLOWCHART:<img width="817" height="737" alt="image" src="https://github.com/user-attachments/assets/818ae4cd-573c-49df-b67f-593c01a0df63" />



<a id="assignment-03"></a>
## Assignment 3 - Display the day of the week using Switch/Case

## CODE:
```
day = int(input("Enter a number from 1 to 7: "))

match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case 4:
        print("Thursday")
    case 5:
        print("Friday")
    case 6:
        print("Saturday")
    case 7:
        print("Sunday")
    case _:
        print("Invalid day number")


```

## OUTPUT:

<img width="425" height="202" alt="image" src="https://github.com/user-attachments/assets/f67e210e-4ec1-4f10-811f-c0a54a5ba7e8" />




<a id="assignment-04"></a>
## Assignment 4 - Simple calculator using Switch/Case
## CODE:
```
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

print("1. Addition")
print("2. Subtraction")
print("3. Multiplication")
print("4. Division")

choice = int(input("Enter your choice: "))

match choice:
    case 1:
        print("Result =", a + b)
    case 2:
        print("Result =", a - b)
    case 3:
        print("Result =", a * b)
    case 4:
        if b != 0:
            print("Result =", a / b)
        else:
            print("Cannot divide by zero")
    case _:
        print("Invalid choice")

```

## OUTPUT:

<img width="380" height="353" alt="image" src="https://github.com/user-attachments/assets/5c823618-d4fd-4966-b9de-e9603c262f1e" />


## FLOWCHART:<img width="1122" height="743" alt="Screenshot 2026-11-29 223734" src="https://github.com/user-attachments/assets/1eac48ea-c0fe-4b89-aad7-46aa24afe298" />




<a id="assignment-05"></a>
## Assignment 5 - Multiplication table from 1 to 10 using a loop
## CODE:
```
num = int(input("Enter a number: "))

for i in range(1, 11):
    print(num, "x", i, "=", num * i)

```

## OUTPUT:

<img width="283" height="413" alt="image" src="https://github.com/user-attachments/assets/89e14a67-958b-4255-872e-2cb3b2150224" />



## ALGORITHM:
```python
Function Main
 Declare Integer num
 Declare Integer i
Input num
For i = 1 to 10
 Output num & "x" & i & "=" & (num * i)
End
End
```

## FLOWCHART:<img width="581" height="497" alt="image" src="https://github.com/user-attachments/assets/3965ef15-cc60-48ae-ab88-bd2e523db40e" />



<a id="assignment-06"></a>
## Assignment 6 - Find the sum of all even numbers from 1 to N
## CODE:
```
n = int(input("Enter the value of N: "))
total = 0

for i in range(2, n + 1, 2):
    total = total + i

print("Sum of even numbers =", total)

```

## OUTPUT:

<img width="471" height="186" alt="image" src="https://github.com/user-attachments/assets/a8c246ff-f015-446b-93e5-41d1e5efe1c8" />

## ALGORITHM:
```python
Function Main
Declare Integer n, i, sum
Input n
 Assign sum = 0
For i = 1 to n
If i % 2 == 0
Assign sum = sum + i
End
 End
Output "Sum of even numbers =" & sum
End

```

## FLOWCHART:<img width="538" height="525" alt="image" src="https://github.com/user-attachments/assets/1e1c204b-6b8d-4215-bb8c-e986833dcca6" />





<a id="assignment-07"></a>
## Assignment 7 - Reverse the digits of a number using a loop

## CODE:
```
num = int(input("Enter a number: "))
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num = num // 10

print("Reversed number =", reverse)

```

## OUTPUT:

<img width="450" height="202" alt="image" src="https://github.com/user-attachments/assets/18dd193e-a79f-4198-a0c1-d1e7debeeaf4" />

## ALGORITHM:
```python
Function Main
 Declare Integer num, reverse, digit
 Input num 26/106
 Assign reverse = 0
 While num > 0
Assign digit = num % 10
Assign reverse = reverse * 10 + digit
 Assign num = num / 10
End
 Output "Reversed number =" & reverse
End

```

## FLOWCHART:<img width="567" height="535" alt="image" src="https://github.com/user-attachments/assets/580f8443-933f-4863-8967-9f5f4dac6041" />


```


<a id="assignment-08"></a>
## Assignment 8 - Display a pattern using nested loops

## CODE:
```
n = int(input("Enter the number of rows: "))

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print("*", end=" ")
    print()

```

## OUTPUT:

<img width="423" height="326" alt="image" src="https://github.com/user-attachments/assets/50a24d5a-d8ea-46b2-887e-f38e96f421ef" />



<a id="assignment-09"></a>
## Assignment 9 -  Search for an element in an array using Linear Search

## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
num = int(input("Enter element to search: "))

found = False

for i in range(len(arr)):
    if arr[i] == num:
        print("Element found at position", i + 1)
        found = True
        break

if not found:
    print("Element not found")

```

## OUTPUT:

<img width="515" height="227" alt="image" src="https://github.com/user-attachments/assets/b8dd1c1b-4ea5-4d96-8406-5f4f49452897" />

## ALGORITHM:
```python
Function Main
   Declare Integer Array arr[5]
   Declare Integer key
   Declare Integer i
   Declare Boolean found
   
   Assign arr[0] = 10
   Assign arr[1] = 20
   Assign arr[2] = 30
   Assign arr[3] = 40
   Assign arr[4] = 50
   Assign i = 0
   Assign found = False
   Input key
   While i < 5 AND found = False
        If arr[i] == key
            Assign found = True
        Else
            Assign i = i + 1
        End
    End
   If found == True
       Output "Element Found"
    Else
        Output "Element not found"
    End
 End
```

## FLOWCHART:<img width="595" height="796" alt="image" src="https://github.com/user-attachments/assets/95062acb-7ad7-455f-ba31-b5413a6c0ef3" />




<a id="assignment-10"></a>
## Assignment 10 - Find the largest element in an array
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))

largest = arr[0]

for i in arr:
    if i > largest:
        largest = i

print("Largest element =", largest)

```

## OUTPUT:

<img width="565" height="206" alt="image" src="https://github.com/user-attachments/assets/738db4c1-4cfe-447c-bcd1-e03882527b23" />


## ALGORITHM:
```python
Function Main
    Declare Integer Array arr[5]
    Declare Integer key, low, high, mid
    Declare Boolean found


    Assign arr[0] = 10
    Assign arr[1] = 20
    Assign arr[2] = 30
    Assign arr[3] = 40
    Assign arr[4] = 50
    Assign low = 0
    Assign high = 4
    Assign found = False
    Input key
    While low <= high AND found = False
        Assign mid = (low + high) / 2
        If arr[mid] = key
            Assign found = True
        Else
            If arr[mid] < key
                Assign low = mid + 1
            Else
                Assign high = mid - 1
            End
       End
 End
 If found = True
     Output "Element found at index " & mid
 Else
     Output "Element not found"
   End
 End
```

## FLOWCHART:<img width="572" height="838" alt="image" src="https://github.com/user-attachments/assets/68dd86bd-dd68-46c2-a32d-56bc63ddcfa9" />




<a id="assignment-11"></a>
## Assignment 11 - Find the smallest element in an array
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))

smallest = arr[0]

for i in arr:
    if i < smallest:
        smallest = i

print("Smallest element =", smallest)

```

## OUTPUT:

<img width="716" height="207" alt="image" src="https://github.com/user-attachments/assets/f37998da-7117-4896-99cc-ffe7ebb52ff7" />





<a id="assignment-12"></a>
## Assignment 12 - Sort an array in ascending order using Bubble Sort

## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))

n = len(arr)

for i in range(n):
    for j in range(n - i - 1):
        if arr[j] > arr[j + 1]:
            arr[j], arr[j + 1] = arr[j + 1], arr[j]

print("Ascending order:", arr)

```

## OUTPUT:

<img width="623" height="187" alt="image" src="https://github.com/user-attachments/assets/f529c329-b83a-4d28-bd12-31441504a537" />



## ALGORITHM:
```python

Function Main
    Declare Integer n, i, j, temp
    Declare Integer Array arr[100]

    Output "Enter the size of the array:"
    Input n

    Assign i = 0
    While i < n
        Output "Enter element:"
        Input arr[i]
        Assign i = i + 1
    End

    Assign i = 0
    While i < n - 1
        Assign j = 0
        While j < n - 1 - i
            If arr[j] > arr[j + 1]
                Assign temp = arr[j]
                Assign arr[j] = arr[j + 1]
                Assign arr[j + 1] = temp
            End
            Assign j = j + 1
        End
        Assign i = i + 1
    End

    Output "Sorted array in ascending order:"
    Assign i = 0
    While i < n
        Output arr[i]
        Assign i = i + 1
    End
End

```

## FLOWCHART:<img width="371" height="657" alt="image" src="https://github.com/user-attachments/assets/2b804cf2-ef92-42cb-9cb9-b966880a1a29" />




<a id="assignment-13"></a>
## Assignment 13 - Sort an array in descending order
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))

n = len(arr)

for i in range(n):
    for j in range(n - i - 1):
        if arr[j] < arr[j + 1]:
            arr[j], arr[j + 1] = arr[j + 1], arr[j]

print("Descending order:", arr)

```

## OUTPUT:

<img width="590" height="187" alt="image" src="https://github.com/user-attachments/assets/a17e647e-0ddf-4903-ba8b-88dda7de0f82" />






<a id="assignment-14"></a>
## Assignment 14 - Insert a new element at the end of an array

## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
num = int(input("Enter element to insert: "))

arr.append(num)

print("Updated array:", arr)

```

## OUTPUT:

<img width="682" height="196" alt="image" src="https://github.com/user-attachments/assets/437e444f-0e32-404b-aceb-61ed1e6fe7f1" />



## ALGORITHM:
```python

Function Main
    Declare Integer n, i, element, newElement
    Declare Integer Array arr[100]

    Output "Enter the size of the array:"
    Input n
    Assign i = 0

    While i < n
        Output "Enter element:"
        Input arr[i]
        Assign i = i + 1
    End

    Output "Enter element to insert:"
    Input newElement
    Assign arr[n] = newElement
    Assign i = 0

    While i < n + 1
        Output arr[i]
        Assign i = i + 1
    End
End

```

## FLOWCHART:<img width="365" height="826" alt="image" src="https://github.com/user-attachments/assets/3c8fb501-a397-4545-8458-1566c1ed1b50" />




<a id="assignment-15"></a>
## Assignment 15 - Insert a new element at a specified position in an array

## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
num = int(input("Enter element to insert: "))
pos = int(input("Enter position: "))

if 1 <= pos <= len(arr) + 1:
    arr.insert(pos - 1, num)
    print("Updated array:", arr)
else:
    print("Invalid position")

```

## OUTPUT:

<img width="772" height="282" alt="image" src="https://github.com/user-attachments/assets/a6761d67-3bf1-4f59-8b41-15b879c36a48" />



## ALGORITHM:
```python

Function Main
    Declare Integer Array arr[100]
    Declare Integer n, i, j, element, newElement, pos

    Output "Enter the size of the array:"
    Input n
    Assign i = 0

    While i < n
        Output "Enter element:"
        Input arr[i]
        Assign i = i + 1
    End

    Output "Enter element to insert:"
    Input newElement
    Output "Enter position:"
    Input pos

    Assign i = n
    While i >= pos
        Assign arr[i] = arr[i - 1]
        Assign i = i - 1
    End

    Assign arr[pos - 1] = newElement
    Output "Array after insertion:"
    Assign i = 0

    While i < n + 1
        Output arr[i]
        Assign i = i + 1
    End
End

```

## FLOWCHART:<img width="367" height="727" alt="image" src="https://github.com/user-attachments/assets/9bc297a5-dd1b-4270-9303-2e4153657045" />




<a id="assignment-16"></a>
## Assignment 16 - Delete an element from a specified position in an array
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
pos = int(input("Enter position to delete: "))

if 1 <= pos <= len(arr):
    arr.pop(pos - 1)
    print("Updated array:", arr)
else:
    print("Invalid position")

```

## OUTPUT:

<img width="610" height="227" alt="image" src="https://github.com/user-attachments/assets/0a968370-4c05-407e-8009-8385c1a37341" />



## ALGORITHM:
```python

Function Main
    Declare Integer n, i, element, pos
    Declare Integer Array arr[100]

    Output "Enter the size of the array:"
    Input n
    Assign i = 0

    While i < n
        Output "Enter element:"
        Input arr[i]
        Assign i = i + 1
    End

    Output "Enter position to delete:"
    Input pos
    Assign i = pos - 1

    While i < n - 1
        Assign arr[i] = arr[i + 1]
        Assign i = i + 1
    End

    Assign n = n - 1
    Output "Array after deletion:"
    Assign i = 0

    While i < n
        Output arr[i]
        Assign i = i + 1
    End
End

```

## FLOWCHART:<img width="207" height="457" alt="image" src="https://github.com/user-attachments/assets/34207c6d-64c7-4f62-925a-2937507d7836" />




<a id="assignment-17"></a>
## Assignment 17 -  Delete a given value from an array by searching for it
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
num = int(input("Enter value to delete: "))

if num in arr:
    arr.remove(num)
    print("Updated array:", arr)
else:
    print("Element not found")

```

## OUTPUT:

<img width="537" height="205" alt="image" src="https://github.com/user-attachments/assets/7464560c-e845-44dd-87ec-103238e4ddd1" />



## ALGORITHM:
```python

Function Main
    Declare Integer n, i, element, value, index
    Declare Integer Array arr[100]

    Output "Enter the size of the array:"
    Input n
    Assign i = 0

    While i < n
        Output "Enter element:"
        Input arr[i]
        Assign i = i + 1
    End

    Output "Enter value to delete:"
    Input value
    Assign index = -1
    Assign i = 0

    While i < n
        If arr[i] == value and index == -1
            Assign index = i
        End
        Assign i = i + 1
    End

    If index != -1
        Assign i = index
        While i < n - 1
            Assign arr[i] = arr[i + 1]
            Assign i = i + 1
        End
        Assign n = n - 1
        Output "Element deleted successfully:"
    Else
        Output "Element not found:"
    End

    Output "Array after deletion:"
    Assign i = 0

    While i < n
        Output arr[i]
        Assign i = i + 1
    End
End

```

## FLOWCHART:<img width="207" height="457" alt="image" src="https://github.com/user-attachments/assets/467bda6a-150e-42b6-988e-677613c7450a" />




<a id="assignment-18"></a>
## Assignment 18 - Bellman-Ford Algorithm
## CODE:
```
def bellman_ford(graph, vertices, edges, source):
    distance = [float('inf')] * vertices
    distance[source] = 0

    for i in range(vertices - 1):
        for u, v, w in edges:
            if distance[u] != float('inf') and distance[u] + w < distance[v]:
                distance[v] = distance[u] + w

    for u, v, w in edges:
        if distance[u] != float('inf') and distance[u] + w < distance[v]:
            print("Negative weight cycle detected")
            return

    print("Vertex\tDistance from Source")
    for i in range(vertices):
        print(i, "\t", distance[i])


vertices = int(input("Enter number of vertices: "))
e = int(input("Enter number of edges: "))
edges = []

for i in range(e):
    u, v, w = map(int, input("Enter source, destination and weight: ").split())
    edges.append((u, v, w))

source = int(input("Enter source vertex: "))
bellman_ford(None, vertices, edges, source)


```

## OUTPUT:

<img width="517" height="397" alt="image" src="https://github.com/user-attachments/assets/695bd9fc-5a8b-4d05-bb7a-3f24184f39de" />



<a id="assignment-19"></a>
## Assignment 19 - Dijkstra's Algorithm
## CODE:
```
import heapq

def dijkstra(graph, source):
    distance = {vertex: float('inf') for vertex in graph}
    distance[source] = 0
    pq = [(0, source)]

    while pq:
        dist, vertex = heapq.heappop(pq)

        if dist > distance[vertex]:
            continue

        for neighbour, weight in graph[vertex]:
            new_dist = dist + weight

            if new_dist < distance[neighbour]:
                distance[neighbour] = new_dist
                heapq.heappush(pq, (new_dist, neighbour))

    print("Vertex\tDistance from Source")
    for vertex in graph:
        print(vertex, "\t", distance[vertex])


graph = {}
n = int(input("Enter number of vertices: "))

for i in range(n):
    graph[i] = []

e = int(input("Enter number of edges: "))

for i in range(e):
    u, v, w = map(int, input("Enter source, destination and weight: ").split())
    graph[u].append((v, w))
    graph[v].append((u, w))

source = int(input("Enter source vertex: "))
dijkstra(graph, source)


```

## OUTPUT:

<img width="696" height="363" alt="image" src="https://github.com/user-attachments/assets/48809ead-4fa9-4581-b536-0af984516e96" />



<a id="assignment-20"></a>
## Assignment 20 - Depth First Search (DFS)
## CODE:
```
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B'],
    'F': ['C']
}

def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()

    visited.add(start)
    print(start, end=" ")

    for neighbour in graph[start]:
        if neighbour not in visited:
            dfs(graph, neighbour, visited)

dfs(graph, 'A')


```

## OUTPUT:

<img width="218" height="145" alt="image" src="https://github.com/user-attachments/assets/e7d8db08-d29b-4034-9fd0-e63669c9fed7" />


<a id="assignment-21"></a>
## Assignment 21 - Breadth First Search (BFS)
## CODE:
```
from collections import deque

graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B'],
    'F': ['C']
}

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)

    while queue:
        vertex = queue.popleft()
        print(vertex, end=" ")

        for neighbour in graph[vertex]:
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append(neighbour)

bfs(graph, 'A')


```

## OUTPUT:

<img width="200" height="197" alt="image" src="https://github.com/user-attachments/assets/b43ebfdb-3fd8-4524-af03-11c92a33d68e" />


<a id="assignment-22"></a>
## Assignment 22 - Graph Creation Using User Input
## CODE:
```
graph = {}

n = int(input("Enter number of vertices: "))
m = int(input("Enter number of edges: "))

for i in range(n):
    vertex = input("Enter vertex: ")
    graph[vertex] = []

for i in range(m):
    u, v = input("Enter edge (u v): ").split()
    graph[u].append(v)
    graph[v].append(u)

print("Graph representation:")

for vertex in graph:
    print(vertex, ":", graph[vertex])


```

## OUTPUT:

<img width="455" height="527" alt="image" src="https://github.com/user-attachments/assets/b0ce5098-740d-4f78-b304-405763e44aac" />



<a id="assignment-23"></a>
## Assignment 23 - Represent Given Directed Graphs
## CODE:
```
graph = {
    'A': ['B', 'C'],
    'B': ['D'],
    'C': ['D'],
    'D': []
}

for vertex in graph:
    print(vertex, "->", graph[vertex])


```

## OUTPUT:

<img width="282" height="197" alt="image" src="https://github.com/user-attachments/assets/c3ccca8b-ee57-418f-afc0-59a1a5b73550" />



<a id="assignment-24"></a>
## Assignment 24 - Graph Representation Using Classes and Objects
## CODE:
```
class Graph:
    def __init__(self):
        self.graph = {}

    def add_edge(self, u, v):
        if u not in self.graph:
            self.graph[u] = []
        if v not in self.graph:
            self.graph[v] = []
        self.graph[u].append(v)
        self.graph[v].append(u)

    def display(self):
        for vertex in self.graph:
            print(vertex, ":", self.graph[vertex])

g = Graph()

g.add_edge(0, 1)
g.add_edge(0, 2)
g.add_edge(1, 3)
g.add_edge(2, 3)

g.display()


```

## OUTPUT:

<img width="331" height="225" alt="image" src="https://github.com/user-attachments/assets/b39cf88c-ebd2-4ea6-8b48-39209cf39281" />




<a id="assignment-25"></a>
## Assignment 25 - Fibonacci Series Using Recursion
## CODE:
```
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

n = int(input("Enter number of terms: "))

if n <= 0:
    print("Enter a positive number")
else:
    for i in range(n):
        print(fibonacci(i), end=" ")


```

## OUTPUT:

<img width="380" height="182" alt="image" src="https://github.com/user-attachments/assets/33579b94-003e-48cb-82e5-7e90c89c8c1e" />



<a id="assignment-26"></a>
## Assignment 26 - Sum of Numbers Using Recursion
## CODE:
```
def sum_numbers(n):
    if n == 0:
        return 0
    return n + sum_numbers(n - 1)

n = int(input("Enter a number: "))

if n < 0:
    print("Enter a non-negative number")
else:
    print("Sum:", sum_numbers(n))


```

## OUTPUT:

<img width="325" height="180" alt="image" src="https://github.com/user-attachments/assets/d7e59e93-08f3-43eb-bccf-1525ecda91ac" />




<a id="assignment-27"></a>
## Assignment 27 - Factorial Using Recursion
## CODE:
```
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

n = int(input("Enter a number: "))

if n < 0:
    print("Factorial is not defined for negative numbers")
else:
    print("Factorial:", factorial(n))


```

## OUTPUT:

<img width="350" height="167" alt="image" src="https://github.com/user-attachments/assets/099067c4-9c48-4c4b-974e-83a12ed1ae89" />




<a id="assignment-28"></a>
## Assignment 28 - Delete Element by Value in Array
## CODE:
```
arr = list(map(int, input("Enter array elements: ").split()))
value = int(input("Enter value to delete: "))

if value in arr:
    arr.remove(value)
    print("Array after deletion:", arr)
else:
    print("Element not found")


```

## OUTPUT:

<img width="665" height="217" alt="image" src="https://github.com/user-attachments/assets/3bd3ea3c-bf02-4768-8cee-9d11128a0dbe" />




<a id="assignment-29"></a>
## Assignment 29 - Graphs
## CODE:
```
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}

for node in graph:
    print(node, ":", graph[node])


```

## OUTPUT:
<img width="448" height="210" alt="image" src="https://github.com/user-attachments/assets/00616e57-92ed-4ed4-be5d-36c293d42c1e" />


<a id="assignment-30"></a>
## Assignment 30 - Graphs 2 (Adjacency Matrix)
## CODE:
```
n = 4
graph = [[0] * n for i in range(n)]

edges = [(0, 1), (0, 2), (1, 3), (2, 3)]

for u, v in edges:
    graph[u][v] = 1
    graph[v][u] = 1

for row in graph:
    print(row)


```

## OUTPUT:

<img width="420" height="227" alt="image" src="https://github.com/user-attachments/assets/b0a0595c-86a9-4a44-bef9-002a93ef3641" />



<a id="assignment-31"></a>
## Assignment 31 - BFS (Breadth First Search)
## CODE:
```
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}

visited = []
queue = [0]

while queue:
    node = queue.pop(0)

    if node not in visited:
        print(node, end=" ")
        visited.append(node)

        for i in graph[node]:
            if i not in visited:
                queue.append(i)

```

## OUTPUT:

<img width="410" height="216" alt="image" src="https://github.com/user-attachments/assets/401899ee-2bf0-41e0-b3e6-4740122fe2bf" />

## ALGORITHM:
```python
1. Start.
2. Create a graph using an adjacency list.
3. Initialize an empty visited list and a queue.
4. Insert the starting node into the queue.
5. Remove the first node from the queue.
6. If the node is not visited, print it and mark it as visited.
7. Add all unvisited adjacent nodes to the queue.
8. Repeat until the queue becomes empty.
9. Stop.
```



<a id="assignment-32"></a>
## Assignment 32 - DFS (Depth First Search)
## CODE:
```
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2]
}

visited = set()

def dfs(node):
    if node not in visited:
        print(node, end=" ")
        visited.add(node)

        for i in graph[node]:
            dfs(i)

dfs(0)

```

## OUTPUT:
<img width="457" height="207" alt="image" src="https://github.com/user-attachments/assets/ea2c33d0-8fd0-436a-8bf0-6b38ea7b5e4f" />

## ALGORITHM:
```python
1. Start.
2. Create a graph using an adjacency list.
3. Initialize an empty visited set.
4. Select the starting node.
5. Check whether the node is visited.
6. If not visited, print it and mark it as visited.
7. Visit all adjacent unvisited nodes recursively.
8. Repeat until all reachable nodes are visited.
9. Stop.
```




<a id="assignment-33"></a>
## Assignment 33 - Directed Graph
## CODE:
```
graph = {
    0: [1, 2],
    1: [3],
    2: [3],
    3: []
}

for node in graph:
    print(node, "->", graph[node])

```

## OUTPUT:

<img width="467" height="217" alt="image" src="https://github.com/user-attachments/assets/9b7edc90-947f-42da-b70c-abc534fcd3b0" />


## ALGORITHM:
```python
1. Start.
2. Create a directed graph using an adjacency list.
3. Store the outgoing edges of each vertex.
4. Traverse each vertex.
5. Display the vertex and its connected vertices.
6. Stop.
```



<a id="assignment-34"></a>
## Assignment 34 - Weighted Graph
## CODE:
```
graph = {
    0: [(1, 5), (2, 10)],
    1: [(2, 3)],
    2: []
}

for node in graph:
    print(node, ":", graph[node])

```

## OUTPUT:

<img width="392" height="206" alt="image" src="https://github.com/user-attachments/assets/1df4ee26-4a86-4084-9e22-9e8dd02821c7" />

## ALGORITHM:
```python
1. Start.
2. Create a weighted graph using an adjacency list.
3. Store connected vertices with their weights.
4. Traverse each vertex.
5. Display the vertex and its adjacent vertices with weights.
6. Stop.
```


<a id="assignment-35"></a>
## Assignment 35 - Undirected Graph
## CODE:
```
graph = {
    0: [1, 2],
    1: [0, 2],
    2: [0, 1, 3],
    3: [2]
}

for node in graph:
    print(node, ":", graph[node])

```

## OUTPUT:

<img width="402" height="230" alt="image" src="https://github.com/user-attachments/assets/dd84b110-e0c0-4946-8cdf-353ff162288b" />

## ALGORITHM:
```python
1. Start.
2. Create an undirected graph.
3. Store the connected vertices in both directions.
4. Traverse each vertex.
5. Display each vertex and its adjacent vertices.
6. Stop.

```



<a id="assignment-36"></a>
## Assignment 36 - Weighted Directed Graph
## CODE:
```
graph = {
    0: [(1, 5), (2, 10)],
    1: [(2, 3)],
    2: [(3, 2)],
    3: []
}

for node in graph:
    print(node, "->", graph[node])

```

## OUTPUT:
<img width="430" height="213" alt="image" src="https://github.com/user-attachments/assets/e678a4e6-9a8c-4534-8a5d-16a39d41d1a2" />

## ALGORITHM:
```python
1. Start.
2. Create a directed weighted graph.
3. Store outgoing edges with their weights.
4. Traverse each vertex.
5. Display the vertex and its outgoing edges with weights.
6. Stop.
```



<a id="assignment-37"></a>
## Assignment 37 - Weighted Undirected Graph
## CODE:
```
graph = {
    0: [(1, 5), (2, 10)],
    1: [(0, 5), (2, 3)],
    2: [(0, 10), (1, 3)]
}

for node in graph:
    print(node, ":", graph[node])

```

## OUTPUT:

<img width="402" height="221" alt="image" src="https://github.com/user-attachments/assets/10be63fa-8a48-4a14-9b2a-b1a40db28270" />


## ALGORITHM:
```python
1. Start.
2. Create an undirected weighted graph.
3. Store each edge with its weight in both directions.
4. Traverse each vertex.
5. Display the vertex and its connected vertices with weights.
6. Stop.
```


<a id="assignment-38"></a>
## Assignment 38 - Dijkstra Algorithm
## CODE:
```
import heapq

graph = {
    0: [(1, 4), (2, 1)],
    1: [(3, 1)],
    2: [(1, 2), (3, 5)],
    3: []
}

dist = {i: float('inf') for i in graph}
dist[0] = 0

pq = [(0, 0)]

while pq:
    d, node = heapq.heappop(pq)

    if d > dist[node]:
        continue

    for neighbour, weight in graph[node]:
        new_dist = d + weight

        if new_dist < dist[neighbour]:
            dist[neighbour] = new_dist
            heapq.heappush(pq, (new_dist, neighbour))

for node in dist:
    print(node, ":", dist[node])

```

## OUTPUT:
<img width="462" height="223" alt="image" src="https://github.com/user-attachments/assets/d14c58b2-c948-4d14-95a0-3b6c4e6c4783" />

## ALGORITHM:
```python
1. Start.
2. Create a weighted graph.
3. Initialize the distance of all vertices as infinity.
4. Set the source vertex distance to zero.
5. Insert the source vertex into a priority queue.
6. Remove the vertex having the minimum distance.
7. Calculate the distance to its adjacent vertices.
8. Update the distance if a shorter path is found.
9. Repeat until the priority queue becomes empty.
10. Display the shortest distances.
11. Stop.
```


<a id="assignment-39"></a>
## Assignment 39 - Bellman Ford Algorithm
## CODE:
```
V = 5

edges = [
    (0, 1, -1),
    (0, 2, 4),
    (1, 2, 3),
    (1, 3, 2),
    (1, 4, 2),
    (3, 2, 5),
    (3, 1, 1),
    (4, 3, -3)
]

dist = [float('inf')] * V
dist[0] = 0

for i in range(V - 1):
    for u, v, w in edges:
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            dist[v] = dist[u] + w

for u, v, w in edges:
    if dist[u] != float('inf') and dist[u] + w < dist[v]:
        print("Negative cycle detected")
        break
else:
    for i in range(V):
        print(i, ":", dist[i])

```

## OUTPUT:

<img width="426" height="240" alt="image" src="https://github.com/user-attachments/assets/e3499161-d11a-41c6-9528-ce6e30eb35c3" />

## ALGORITHM:
```
1. Start.
2. Define the number of vertices and edges.
3. Initialize all distances as infinity.
4. Set the source vertex distance to zero.
5. Repeat the relaxation process V-1 times.
6. For every edge, calculate the new distance.
7. Update the distance if a shorter path is found.
8. Check all edges again for a negative weight cycle.
9. If a negative cycle exists, display a message.
10. Otherwise, display the shortest distances.
11. Stop.
```


<a id="assignment-40"></a>
## Assignment 40 - Execution Time
## CODE:
```
import time

def bubble_sort(arr):
    n = len(arr)

    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

arr = [64, 34, 25, 12, 22, 11, 90]

start = time.time()
bubble_sort(arr)
end = time.time()

print("Sorted array:", arr)
print("Execution time:", end - start, "seconds")

```

## OUTPUT:

<img width="586" height="208" alt="image" src="https://github.com/user-attachments/assets/43a816af-c583-437b-9ecf-4142fdd00925" />

## ALGORITHM:
```
1. Start.
2. Define a list of elements.
3. Create a sorting function using Bubble Sort.
4. Record the starting time.
5. Perform Bubble Sort on the list.
6. Record the ending time.
7. Calculate execution time by subtracting start time from end time.
8. Display the sorted list and execution time.
9. Stop.

```



<a id="assignment-41"></a>
## Assignment 41 - Memory Used
## CODE:
```
import sys

arr = [10, 20, 30, 40, 50]

memory = sys.getsizeof(arr)

print("Array:", arr)
print("Memory used:", memory, "bytes")

```

## OUTPUT:

<img width="412" height="186" alt="image" src="https://github.com/user-attachments/assets/3f7e3eb2-bb23-41b5-b64d-0eb042743984" />

## ALGORITHM:
```
1. Start.
2. Create a list of elements.
3. Use the sys.getsizeof() function to calculate memory usage.
4. Store the memory size in a variable.
5. Display the list and memory used in bytes.
6. Stop.
```



















