# Data-Structure-02
# Queue ADT using Singly Linked List

class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class Queue:
    def __init__(self):
        self.front = None
        self.rear=None

queue = Queue()

while True:
    print("\n--- Queue ADT using Singly Linked List ---")
    print("1. Enqueue")
    print("2. Dequeue")
    print("3. Display")
    print("4. Exit")
--- Queue ADT using Singly Linked List ---
1. Enqueue
2. Dequeue
3. Display
4. Exit
Enter your choice: 1
Enter element to enqueue: 10
Element enqueued successfully.

Enter your choice: 1
Enter element to enqueue: 20
Element enqueued successfully.

Enter your choice: 3
Queue elements are:
10
20

Enter your choice: 2
Dequeued element is: 10
    choice = int(input("Enter your choice: "))

    
