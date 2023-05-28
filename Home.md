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
