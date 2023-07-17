1.Generating  random number

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int start, end, num_ints;
    printf("Enter the start of the range: ");
    scanf("%d", &start);
    printf("Enter the end of the range: ");
    scanf("%d", &end);
    printf("Enter the number of random integers to generate: ");
    scanf("%d", &num_ints);


    srand(time(NULL));


    int i;
    int random_ints[num_ints];
    for (i = 0; i < num_ints; i++) {
        random_ints[i] = rand() % (end - start + 1) + start;
    }


    char file_name[50];
    printf("Enter the name of the file to save: ");
    scanf("%s", file_name);


    FILE *f = fopen(file_name, "w");
    if (f == NULL) {
        printf("Error opening file.\n");
        return 1;
    }
    for (i = 0; i < num_ints; i++) {
        fprintf(f, "%d\n", random_ints[i]);
    }
    fclose(f);

    printf("%d random integers have been generated and saved to %s.\n", num_ints, file_name);
    return 0;
}



2.sorting the generated number

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
  int n, i, j, temp;

  printf("Enter the number of elements to be sorted: ");
  scanf("%d", &n);

  int arr[n];

  // Seed the random number generator
  srand(time(NULL));

  // Generate 'n' random numbers between 1 and 100
  printf("Generating %d random numbers...\n", n);
  for (i = 0; i < n; i++) {
    arr[i] = rand() % 100 + 1;
  }

  // Perform bubble sort
  for (i = 0; i < n-1; i++) {
    for (j = 0; j < n-i-1; j++) {
      if (arr[j] > arr[j+1]) {
        temp = arr[j];
        arr[j] = arr[j+1];
        arr[j+1] = temp;
      }
    }
  }

  // Print sorted array
  printf("Sorted array:\n");
  for (i = 0; i < n; i++) {
    printf("%d ", arr[i]);
  }

  // Save sorted array to file
  FILE *fp;
  fp = fopen("sorted_numbers.txt", "w");

  if (fp == NULL) {
    printf("Unable to create file.\n");
    return 1;
  }

  fprintf(fp, "Sorted array:\n");
  for (i = 0; i < n; i++) {
    fprintf(fp, "%d ", arr[i]);
  }

  fclose(fp);

  return 0;
}

3.Log file


#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
  int n, i, j, temp;
  clock_t start, end;
  double cpu_time_used;

  printf("Enter the number of elements to be sorted: ");
  scanf("%d", &n);

  int arr[n];


  srand(time(NULL));


  printf("Generating %d random numbers...\n", n);
  for (i = 0; i < n; i++) {
    arr[i] = rand() % 100 + 1;
  }


  start = clock();


  for (i = 0; i < n-1; i++) {
    for (j = 0; j < n-i-1; j++) {
      if (arr[j] > arr[j+1]) {
        temp = arr[j];
        arr[j] = arr[j+1];
        arr[j+1] = temp;
      }
    }
  }


  end = clock();


  cpu_time_used = ((double) (end - start)) / CLOCKS_PER_SEC;


  printf("Sorted array:\n");
  for (i = 0; i < n; i++) {
    printf("%d ", arr[i]);
  }


  FILE *fp;
  fp = fopen("sorted.txt", "w");

  if (fp == NULL) {
    printf("Unable to create file.\n");
    return 1;
  }

  fprintf(fp, "Sorted array:\n");
  for (i = 0; i < n; i++) {
    fprintf(fp, "%d ", arr[i]);
  }

  fprintf(fp, "\nTime taken to sort: %f seconds", cpu_time_used);

  fclose(fp);

  return 0;
}


4.stacks  operation on push,pop,operation file


#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define STACK_SIZE 10

struct Stack {
    int items[STACK_SIZE];
    int top;
};

void push(struct Stack* stack, int item, FILE* push_log_file) {
    if (stack->top == STACK_SIZE - 1) {
        printf("Stack overflow! Skipping push of %d.\n", item);
        return;
    }
    stack->top++;
    stack->items[stack->top] = item;
    fprintf(push_log_file, "Pushed %d onto the stack.\n", item);
}

int pop(struct Stack* stack, FILE* pop_log_file) {
    if (stack->top == -1) {
        printf("Stack underflow!\n");
        return -1;
    }
    int item = stack->items[stack->top];
    stack->top--;
    fprintf(pop_log_file, "Popped %d from the stack.\n", item);
    return item;
}

int main() {
    struct Stack stack;
    stack.top = -1;

    FILE* random_file = fopen("random.txt", "r");
    FILE* push_log_file = fopen("push.txt", "w");
    FILE* pop_log_file = fopen("pop.txt", "w");
    FILE* operation_log_file = fopen("operation.txt", "w");

    if (random_file == NULL || push_log_file == NULL || pop_log_file == NULL || operation_log_file == NULL) {
        printf("Error opening files!\n");
        exit(1);
    }

    int number;
    while (fscanf(random_file, "%d", &number) == 1) {
        push(&stack, number, push_log_file);
        fprintf(operation_log_file, "Pushed %d onto the stack.\n", number);
    }

    while (stack.top != -1) {
        int item = pop(&stack, pop_log_file);
        fprintf(operation_log_file, "Popped %d from the stack.\n", item);
    }

    fclose(random_file);
    fclose(push_log_file);
    fclose(pop_log_file);
    fclose(operation_log_file);

    return 0;
}



5. Queues operation on enqueue,dequeue,operation



#include <stdio.h>
#include <stdlib.h>

struct Queue {
    int* items;
    int front;
    int rear;
    int size;
};

void enqueue(struct Queue* queue, int item, FILE* enqueue_log_file) {
    queue->rear = (queue->rear + 1) % queue->size;
    queue->items[queue->rear] = item;
    fprintf(enqueue_log_file, "Enqueued %d into the queue.\n", item);
}

int dequeue(struct Queue* queue, FILE* dequeue_log_file) {
    int item = queue->items[queue->front];
    queue->front = (queue->front + 1) % queue->size;
    fprintf(dequeue_log_file, "Dequeued %d from the queue.\n", item);
    return item;
}

void performOperation(struct Queue* queue, char operation, FILE* operation_log_file) {
    int operand1, operand2, result;
    operand1 = dequeue(queue, operation_log_file);
    operand2 = dequeue(queue, operation_log_file);
    switch (operation) {
        case '+':
            result = operand1 + operand2;
            break;
        case '-':
            result = operand1 - operand2;
            break;
        case '*':
            result = operand1 * operand2;
            break;
        case '/':
            result = operand1 / operand2;
            break;
        default:
            printf("Invalid operation. Skipping...\n");
            return;
    }
    enqueue(queue, result, operation_log_file);
    fprintf(operation_log_file, "Performed operation: %d %c %d = %d\n", operand1, operation, operand2, result);
}

int main() {
    FILE* random_file = fopen("random.txt", "r");
    FILE* enqueue_log_file = fopen("enqueue.txt", "w");
    FILE* dequeue_log_file = fopen("dequeue.txt", "w");
    FILE* operation_log_file = fopen("operation.txt", "w");

    if (random_file == NULL || enqueue_log_file == NULL || dequeue_log_file == NULL || operation_log_file == NULL) {
        printf("Error opening files!\n");
        exit(1);
    }

    struct Queue queue;
    queue.front = 0;
    queue.rear = -1;
    queue.size = 0;
    queue.items = NULL;

    int number;
    int count = 0;
    while (fscanf(random_file, "%d", &number) == 1) {
        if (count == 0) {
            queue.size = 1;
            queue.items = (int*)malloc(sizeof(int) * queue.size);
        } else if (count == queue.size) {
            queue.size *= 2;
            queue.items = (int*)realloc(queue.items, sizeof(int) * queue.size);
        }
        enqueue(&queue, number, enqueue_log_file);
        fprintf(operation_log_file, "Enqueued %d into the queue.\n", number);
        count++;
    }

    performOperation(&queue, '+', operation_log_file);
    performOperation(&queue, '-', operation_log_file);
    performOperation(&queue, '*', operation_log_file);
    performOperation(&queue, '/', operation_log_file);

    int num_elements = count;
    while (num_elements > 1) {
        int item = dequeue(&queue, dequeue_log_file);
        fprintf(operation_log_file, "Dequeued %d from the queue.\n", item);
        num_elements--;
    }

    fclose(random_file);
    fclose(enqueue_log_file);
    fclose(dequeue_log_file);
    fclose(operation_log_file);
    free(queue.items);

    return 0;
}


6. Linked list


#include <stdio.h>
#include <stdlib.h>
#include <time.h>
struct node
{
    int data;
    struct node *next;
};
void random(struct node **, int, int, int);
void sort(struct node **, int);
int main()
{
    struct node *head = NULL;
    int l, h, n, i;
    char t;
    printf("enter range L-H and size\n");
    scanf("%d%d%d", &l, &h, &n);
    random(&head, l, h, n);
    sort(&head, n);
}
void random(struct node **head, int l, int h, int n)
{

    int i, r;
    FILE *fp;
    fp = fopen("input.txt", "w");
    for (i = 0; i < n; i++)
    {
        struct node *p;
        p = (struct node *)malloc(sizeof(struct node));
        p->data = rand() % (h - l) + l;
        p->next = *head;
        *head = p;
        fprintf(fp, "%d\t", p->data);
    }
    fclose(fp);
}

void sort(struct node **head, int n)
{
    struct node *top;
    struct node *bot;
    top = *head;
    clock_t start, stop;
    int i, j, x, min, test;
    char t;
    printf("sort method m,b,s,a(all)");
    scanf("%*c%c", &t);
    printf("enter no to be sorted");
    scanf("%d", &x);
    FILE *fp;
    FILE *tp;
    fp = fopen("output.txt", "w");
    tp = fopen("log.txt", "w");

    if (t == 's' || t == 'a')
    {
        start = clock();
        for (i = 0; i < x; i++)
        {
            min = top->data;
            bot = top;

            for (j = i; j < n; j++)
            {

                if (min > (bot->data))
                {
                    min = bot->data;
                    bot->data = top->data;
                    top->data = min;
                }
                bot = bot->next;
            }
            fprintf(fp, "%d\t", min);
            top = top->next;
        }
        fprintf(fp, "\n");
        stop = clock();
        float time_r = (float)(stop - start) / CLOCKS_PER_SEC;
        fprintf(tp, "selection  %d   %f sec\n", x, time_r);
    }

}


7. AVL



#include <stdio.h>
#include <stdlib.h>
#include <time.h>

struct Node {
    int key;
    struct Node* left;
    struct Node* right;
    int height;
};

int max(int a, int b) {
    return (a > b) ? a : b;
}

int getHeight(struct Node* node) {
    if (node == NULL) {
        return 0;
    }
    return node->height;
}

int getBalance(struct Node* node) {
    if (node == NULL) {
        return 0;
    }
    return getHeight(node->left) - getHeight(node->right);
}

struct Node* createNode(int key) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->key = key;
    newNode->left = NULL;
    newNode->right = NULL;
    newNode->height = 1;
    return newNode;
}

struct Node* rightRotate(struct Node* y) {
    struct Node* x = y->left;
    struct Node* T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;

    return x;
}

struct Node* leftRotate(struct Node* x) {
    struct Node* y = x->right;
    struct Node* T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;

    return y;
}

struct Node* insert(struct Node* root, int key);
struct Node* delete(struct Node* root, int key);

struct Node* insert(struct Node* root, int key) {
    if (root == NULL) {
        return createNode(key);
    }

    if (key < root->key) {
        root->left = insert(root->left, key);
    } else if (key > root->key) {
        root->right = insert(root->right, key);
    } else {
        return root;
    }

    root->height = 1 + max(getHeight(root->left), getHeight(root->right));

    int balance = getBalance(root);

    if (balance > 1 && key < root->left->key) {
        return rightRotate(root);
    }

    if (balance < -1 && key > root->right->key) {
        return leftRotate(root);
    }

    if (balance > 1 && key > root->left->key) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    if (balance < -1 && key < root->right->key) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

struct Node* minValueNode(struct Node* node) {
    struct Node* current = node;

    while (current->left != NULL) {
        current = current->left;
    }

    return current;
}

struct Node* delete(struct Node* root, int key) {
    if (root == NULL) {
        return root;
    }

    if (key < root->key) {
        root->left = delete(root->left, key);
    } else if (key > root->key) {
        root->right = delete(root->right, key);
    } else {
        if ((root->left == NULL) || (root->right == NULL)) {
            struct Node* temp = root->left ? root->left : root->right;

            if (temp == NULL) {
                temp = root;
                root = NULL;
            } else {
                *root = *temp;
            }

            free(temp);
        } else {
            struct Node* temp = minValueNode(root->right);

            root->key = temp->key;
            root->right = delete(root->right, temp->key);
        }
    }

    if (root == NULL) {
        return root;
    }

    root->height = 1 + max(getHeight(root->left), getHeight(root->right));

    int balance = getBalance(root);

    if (balance > 1 && getBalance(root->left) >= 0) {
        return rightRotate(root);
    }

    if (balance > 1 && getBalance(root->left) < 0) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    if (balance < -1 && getBalance(root->right) <= 0) {
        return leftRotate(root);
    }

    if (balance < -1 && getBalance(root->right) > 0) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

void savePreorderToFile(struct Node* root, FILE* file) {
    if (root != NULL) {
        fprintf(file, "%d ", root->key);
        savePreorderToFile(root->left, file);
        savePreorderToFile(root->right, file);
    }
}

void saveInorderToFile(struct Node* root, FILE* file) {
    if (root != NULL) {
        saveInorderToFile(root->left, file);
        fprintf(file, "%d ", root->key);
        saveInorderToFile(root->right, file);
    }
}

void savePostorderToFile(struct Node* root, FILE* file) {
    if (root != NULL) {
        savePostorderToFile(root->left, file);
        savePostorderToFile(root->right, file);
        fprintf(file, "%d ", root->key);
    }
}

void display(struct Node* root, int level) {  int i;
    if (root != NULL) {
        display(root->right, level + 1);
        printf("\n");
        if (root == NULL) {

            for (i = 0; i < level; i++) {
                printf("\t");
            }
            printf("----->");
        } else {
            for ( i = 0; i < level; i++) {
                printf("\t");
            }
            printf("%d", root->key);
        }
        display(root->left, level + 1);
    }
}

int main() {
    struct Node* root = NULL;

    srand(time(0));

    int choice, key,i;

    int numRandomNumbers;  /* Variable to store the number of random numbers*/

    printf("Enter the number of random numbers to generate: ");
    scanf("%d", &numRandomNumbers);

    /* Generate random numbers and insert them into the AVL tree*/
    for ( i = 0; i < numRandomNumbers; i++) {
        key = rand() % 100;  /* Generate a random number between 0 and 99*/
    root = insert(root, key);
    }

    while (1) {
        printf("\n--------------------------------------\n");
        printf("AVL Tree Menu:\n");
        printf("--------------------------------------\n");
        printf("1. Insert\n");
        printf("2. Delete\n");
        printf("3. Display\n");
        printf("4. Save Preorder Traversal to File\n");
        printf("5. Save Inorder Traversal to File\n");
        printf("6. Save Postorder Traversal to File\n");
        printf("7. Exit\n");
        printf("--------------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        printf("--------------------------------------\n");

        switch (choice) {
            case 1:
                printf("Enter the key to insert: ");
                scanf("%d", &key);
                root = insert(root, key);
                printf("Key %d inserted successfully.\n", key);
                break;

            case 2:
                if (root == NULL) {
                    printf("The tree is empty.\n");
                } else {
                    printf("Enter the key to delete: ");
                    scanf("%d", &key);
                    root = delete(root, key);
                    printf("Key %d deleted successfully.\n", key);
                }
                break;

            case 3:
                if (root == NULL) {
                    printf("The tree is empty.\n");
                } else {
                    printf("AVL Tree:\n");
                    display(root, 1);
                    printf("\n");
                }
                break;

            case 4: {
                FILE* file = fopen("preorder.txt", "w");
                if (file == NULL) {
                    printf("Error opening file.\n");
                } else {
                    savePreorderToFile(root, file);
                    fclose(file);
                    printf("Preorder traversal saved to file 'preorder.txt' successfully.\n");
                }
                break;
            }

            case 5: {
                FILE* file = fopen("inorder.txt", "w");
                if (file == NULL) {
                    printf("Error opening file.\n");
                } else {
                    saveInorderToFile(root, file);
                    fclose(file);
                    printf("Inorder traversal saved to file 'inorder.txt' successfully.\n");
                }
                break;
            }

            case 6: {
                FILE* file = fopen("postorder.txt", "w");
                if (file == NULL) {
                    printf("Error opening file.\n");
                } else {
                    savePostorderToFile(root, file);
                    fclose(file);
                    printf("Postorder traversal saved to file 'postorder.txt' successfully.\n");
                }
                break;
            }

            case 7:
                printf("Exiting the program...\n");
                exit(0);

            default:
                printf("Invalid choice. Please enter a valid option.\n");
        }
    }

    return 0;
}



8. BFS



#include <stdio.h>
#include <stdlib.h>

#define MAX_VERTICES 100

typedef struct
{
    int data[MAX_VERTICES];
    int front;
    int rear;
} Queue;

void initializeQueue(Queue *queue)
{
    queue->front = -1;
    queue->rear = -1;
}

int isQueueEmpty(Queue *queue)
{
    return queue->front == -1;
}

void enqueue(Queue *queue, int value)
{
    if (queue->front == -1)
    {
        queue->front = 0;
    }
    queue->rear++;
    queue->data[queue->rear] = value;
}

int dequeue(Queue *queue)
{
    int value = queue->data[queue->front];
    if (queue->front == queue->rear)
    {
        queue->front = -1;
        queue->rear = -1;
    }
    else
    {
        queue->front++;
    }
    return value;
}

void printGraphMatrix(int adj[][MAX_VERTICES], int no_vertices)
{
    int i, j;
    for (i = 0; i < no_vertices; i++)
    {
        for (j = 0; j < no_vertices; j++)
        {
            printf("%d\t", adj[i][j]);
        }
        printf("\n");
    }
}

void printGraphList(int adj[][MAX_VERTICES], int no_vertices)
{
    int i, j;
    for (i = 0; i < no_vertices; i++)
    {
        printf("Adjacent vertices of vertex %d: ", i);
        for (j = 0; j < no_vertices; j++)
        {
            if (adj[i][j] == 1)
                printf("%d ", j);
        }
        printf("\n");
    }
}

void saveGraphToFile(int adj[][MAX_VERTICES], int no_vertices)
{
    FILE *file;
    file = fopen("graph.txt", "w");
    if (file == NULL)
    {
        printf("Unable to open the file.\n");
        return;
    }

    int i, j;
    fprintf(file, "Adjacency Matrix:\n");
    for (i = 0; i < no_vertices; i++)
    {
        for (j = 0; j < no_vertices; j++)
        {
            fprintf(file, "%d\t", adj[i][j]);
        }
        fprintf(file, "\n");
    }

    fprintf(file, "\nAdjacency List:\n");
    for (i = 0; i < no_vertices; i++)
    {
        fprintf(file, "Adjacent vertices of vertex %d: ", i);
        for (j = 0; j < no_vertices; j++)
        {
            if (adj[i][j] == 1)
                fprintf(file, "%d ", j);
        }
        fprintf(file, "\n");
    }

    fclose(file);
    printf("Graph has been saved to graph.txt file.\n");
}

void BFS(int adj[][MAX_VERTICES], int no_vertices, int startVertex)
{
    int i;
    int visited[MAX_VERTICES] = {0};
    Queue queue;
    initializeQueue(&queue);

    enqueue(&queue, startVertex);
    visited[startVertex] = 1;

    printf("BFS traversal starting from vertex %d: ", startVertex);

    while (!isQueueEmpty(&queue))
    {
        int currentVertex = dequeue(&queue);
        printf("%d ", currentVertex);

        for (i = 0; i < no_vertices; i++)
        {
            if (adj[currentVertex][i] == 1 && visited[i] == 0)
            {
                enqueue(&queue, i);
                visited[i] = 1;
            }
        }
    }

    printf("\n");
}

int main()
{
    int s = 0, d = 0;
    int i, j, k;
    int no_vertices;

    printf("\nEnter the number of vertices: ");
    scanf("%d", &no_vertices);

    int adjMatrix[MAX_VERTICES][MAX_VERTICES];

    for (i = 0; i < no_vertices; i++)
    {
        for (j = 0; j < no_vertices; j++)
        {
            adjMatrix[i][j] = 0;
        }
    }

    for (k = 0; k < no_vertices; k++)
    {
        while (1)
        {
            printf("Enter an edge from node (0 to %d) to node (0 to %d): ", no_vertices - 1, no_vertices - 1);
            if (scanf("%d %d", &s, &d) != 2 || s < 0 || s >= no_vertices || d < 0 || d >= no_vertices)
            {
                printf("Invalid input! Please enter valid node indices.\n");

                while (getchar() != '\n')
                    continue;
                continue;
            }
            break;
        }

        adjMatrix[s][d] = 1;
        adjMatrix[d][s] = 1;
    }

    printf("\nAdjacency Matrix:\n");
    printGraphMatrix(adjMatrix, no_vertices);

    printf("\nAdjacency List:\n");
    printGraphList(adjMatrix, no_vertices);

    saveGraphToFile(adjMatrix, no_vertices);

    int startVertex;
    for (i = 0; i < no_vertices; i++)
    {
        printf("Enter the starting vertex for BFS: ");
        scanf("%d", &startVertex);
        BFS(adjMatrix, no_vertices, startVertex);
    }

    return 0;
}


9. BFS


#include<stdio.h>
#include<stdlib.h>

#define MAX_VERTICES 100

typedef struct
{
    int data[MAX_VERTICES];
    int top;
} Stack;

void initializeStack(Stack* stack)
{
    stack->top = -1;
}

int isStackEmpty(Stack* stack)
{
    return stack->top == -1;
}

void push(Stack* stack, int value)
{
    stack->data[++stack->top] = value;
}

int pop(Stack* stack) {
    return stack->data[stack->top--];
}

void printGraphMatrix(int adj[][MAX_VERTICES], int no_vertices)
{
    int i, j;
    for (i = 0; i < no_vertices; i++)
    {
        for (j = 0; j < no_vertices; j++)
        {
            printf("%d\t", adj[i][j]);
        }
        printf("\n");
    }
}

void printGraphList(int adj[][MAX_VERTICES], int no_vertices)
{
    int i, j;
    for (i = 0; i < no_vertices; i++)
    {
        printf("Adjacent vertices of vertex %d: ", i);
        for (j = 0; j < no_vertices; j++)
        {
            if (adj[i][j] == 1)
                printf("%d ", j);
        }
        printf("\n");
    }
}

void saveGraphToFile(int adj[][MAX_VERTICES], int no_vertices)
{
    FILE *file;
    file = fopen("graph.txt", "w");
    if (file == NULL)
    {
        printf("Unable to open the file.\n");
        return;
    }

    int i, j;
    fprintf(file, "Adjacency Matrix:\n");
    for (i = 0; i < no_vertices; i++)
    {
        for (j = 0; j < no_vertices; j++)
        {
            fprintf(file, "%d\t", adj[i][j]);
        }
        fprintf(file, "\n");
    }

    fprintf(file, "\nAdjacency List:\n");
    for (i = 0; i < no_vertices; i++)
    {
        fprintf(file, "Adjacent vertices of vertex %d: ", i);
        for (j = 0; j < no_vertices; j++)
        {
            if (adj[i][j] == 1)
                fprintf(file, "%d ", j);
        }
        fprintf(file, "\n");
    }

    fclose(file);
    printf("Graph has been saved to graph.txt file.\n");
}


void DFS(int adj[][MAX_VERTICES], int no_vertices, int startVertex)
{        int i;
    int visited[MAX_VERTICES] = {0};
    Stack stack;
    initializeStack(&stack);

    push(&stack, startVertex);
    visited[startVertex] = 1;

   printf("DFS traversal starting from vertex %d: ", startVertex);




    while (!isStackEmpty(&stack))
        {
        int currentVertex = pop(&stack);
        printf("%d ", currentVertex);

        int i;
        for (i = 0; i < no_vertices; i++)
            {
            if (adj[currentVertex][i] == 1 && visited[i] == 0) {
                push(&stack, i);
                visited[i] = 1;
            }
        }
    }

    printf("\n");
}

int main()
{
    int s = 0, d = 0;
    int i, j;
    int no_vertices;

    printf("\nEnter the number of vertices: ");
    scanf("%d", &no_vertices);

    int adjMatrix[MAX_VERTICES][MAX_VERTICES];

    for (i = 0; i < no_vertices; i++)
    {
        for (j= 0; j < no_vertices; j++)
        {
            adjMatrix[i][j] = 0;
        }
    }
for(i=0;i<no_vertices;i++)
{


    if (s <= no_vertices && d <= no_vertices)
    {
        printf("Enter an edge from node (0 to %d) to node (0 to %d): ", no_vertices -1 , no_vertices -1);
        scanf("%d %d", &s, &d);
    }
        if (s == no_vertices || d == no_vertices)
            break;

 if (s < 0 || s >= no_vertices || d < 0 || d >= no_vertices)
        {
            printf("Invalid input! Please enter valid node indices.\n");
            continue;
        }

        adjMatrix[s][d] = 1;
        adjMatrix[d][s] = 1;
    }

    printf("\nAdjacency Matrix:\n");
    printGraphMatrix(adjMatrix, no_vertices);

    printf("\nAdjacency List:\n");
    printGraphList(adjMatrix, no_vertices);

    saveGraphToFile(adjMatrix, no_vertices);

    int startVertex;
    for(i=0;i<no_vertices;i++)
        {
          printf("Enter the starting vertex for DFS: ");
          scanf("%d", &startVertex);
    DFS(adjMatrix, no_vertices, startVertex);
        }

    return 0;
}