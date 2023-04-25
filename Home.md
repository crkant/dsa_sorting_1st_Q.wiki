Welcome to the dsa_sorting_1st_Q wiki!
#include <stdio.h>
#include <stdlib.h>

// Function to heapify a subtree rooted at index i in arr[] of size n
void heapify(int arr[], int n, int i) {
    int largest = i; // Initialize largest as root
    int l = 2 * i + 1; // left child index
    int r = 2 * i + 2; // right child index

    // If left child is larger than root
    if (l < n && arr[l] > arr[largest])
        largest = l;

    // If right child is larger than largest so far
    if (r < n && arr[r] > arr[largest])
        largest = r;

    // If largest is not root
    if (largest != i) {
        int temp = arr[i];
        arr[i] = arr[largest];
        arr[largest] = temp;

        // Recursively heapify the affected sub-tree
        heapify(arr, n, largest);
    }
}

// Heap sort function to sort an array of size n
void heapSort(int arr[], int n) {
    // Build heap (rearrange array)
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);

    // One by one extract an element from heap
    for (int i = n - 1; i > 0; i--) {
        // Move current root to end
        int temp = arr[0];
        arr[0] = arr[i];
        arr[i] = temp;

        // call max heapify on the reduced heap
        heapify(arr, i, 0);
    }
}

int main() {
    FILE *inputFile, *outputFile;
    int *arr, i, n;

    // Open the input file
    inputFile = fopen("random_numbers1.txt", "r");
    if (inputFile == NULL) {
        printf("Error: input file not found.");
        exit(1);
    }

    // Read the size of the array from the input file
    fscanf(inputFile, "%d", &n);

    // Allocate memory for the array
    arr = (int*) malloc(n * sizeof(int));

    // Read the numbers from the input file and store them in the array
    for (i = 0; i < n; i++) {
        fscanf(inputFile, "%d", &arr[i]);
    }

    // Close the input file
    fclose(inputFile);

    // Sort the array using heap sort
    heapSort(arr, n);

    // Open the output file
    outputFile = fopen("output.txt", "w");
    if (outputFile == NULL) {
        printf("Error: output file not found.");
        exit(1);
    }

    // Write the sorted numbers to the output file
    for (i = 0; i < n; i++) {
        fprintf(outputFile, "%d ", arr[i]);
    }

    // Close the output file
    fclose(outputFile);

    // Free the memory allocated for the array
    free(arr);

    return 0;
}






2nd bit

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

void printRandoms(int lower, int upper,int count,FILE *fp)
{
	int i;
	for (i = 0; i < count; i++) {
		int num = (rand() %
		(upper - lower + 1)) + lower;
		fprintf(fp, "%d\n",num); // write the number to the file
	}
}
int main()
{
    int i,lower,upper,count;
    FILE *fp;

    srand(time(0)); // seed the random number generator

    fp = fopen("random_numbers1.txt", "w"); // open the file for writing
    printf("Enter the values of lower, upper, count");
    scanf("%d%d%d",&lower,&upper,&count);
    printRandoms(lower, upper, count,fp);


    fclose(fp); // close the file

    printf("Random numbers written to file!\n");

    return 0;
}



3rd bit


#include <stdio.h>
#include <stdlib.h>
#include <time.h>

void printRandoms(int lower, int upper,int count,FILE *fp)
{
	int i;
	for (i = 0; i < count; i++) {
		int num = (rand() %
		(upper - lower + 1)) + lower;

		fprintf(fp, "%d\n",num); // write the number to the file
	}
}
void heapify(int arr[], int n, int i) {
    int largest = i; // Initialize largest as root
    int l = 2 * i + 1; // left child index
    int r = 2 * i + 2; // right child index

    // If left child is larger than root
    if (l < n && arr[l] > arr[largest])
        largest = l;

    // If right child is larger than largest so far
    if (r < n && arr[r] > arr[largest])
        largest = r;

    // If largest is not root
    if (largest != i) {
        int temp = arr[i];
        arr[i] = arr[largest];
        arr[largest] = temp;

        // Recursively heapify the affected sub-tree
        heapify(arr, n, largest);
    }
}
void heapSort(int arr[], int n) {
    // Build heap (rearrange array)
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i);

    // One by one extract an element from heap
    for (int i = n - 1; i > 0; i--) {
        // Move current root to end
        int temp = arr[0];
        arr[0] = arr[i];
        arr[i] = temp;

        // call max heapify on the reduced heap
        heapify(arr, i, 0);
    }
}
void read_sort(FILE *fp,FILE *dp)
{
    int num,*arr,n;
    fp=fopen("random_numbers.txt", "r");
    printf("Contents before sorting are");
   while (fscanf(fp, "%d", &num) != EOF) {
        printf("%d ", num);
    }
    // Read the size of the array from the input file
    fscanf(fp, "%d", &n);
     // Allocate memory for the array
    arr = (int*) malloc(n * sizeof(int));

    // Read the numbers from the input file and store them in the array
    for (int i = 0; i < n; i++) {
        fscanf(fp, "%d", &arr[i]);
    }
    fclose(fp);

    // Sort the array using heap sort
    heapSort(arr, n);
    dp = fopen("output.txt", "w");
    if (dp == NULL) {
        printf("Error: output file not found.");
        exit(1);
    }

    // Write the sorted numbers to the output file
    for (int i = 0; i < n; i++) {
        fprintf(dp, "%d ", arr[i]);
    }

    // Close the output file
    fclose(dp);
    free(arr);
}
int main()
{
    int i,lower,upper,count;
    FILE *fp,*dp;

    srand(time(0)); // seed the random number generator

    fp = fopen("random_numbers.txt", "w"); // open the file for writing
    printf("Enter the values of lower, upper, count");
    scanf("%d%d%d",&lower,&upper,&count);
    printRandoms(lower, upper, count,fp);

    fclose(fp); // close the file

    printf("Random numbers written to file!\n");
    read_sort(fp,dp);

    return 0;
}

