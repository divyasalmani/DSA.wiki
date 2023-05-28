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