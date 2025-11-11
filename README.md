# coc-project-the-bank-queue-poisson-simulator
This program simulates an 8-hour day at a bank using a Poisson process to model random customer arrivals. It calculates the mean, median, mode, standard deviation, and longest wait times of customers.

#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <time.h>

#define SIMULATION_TIME 480   // 8 hours = 480 minutes

// Structure to store each customer's data
typedef struct Customer {
    int arrival_time;
    int service_start_time;
    int service_end_time;
    struct Customer *next;
} Customer;

// Function prototypes
int poissonRandom(double lambda);
void enqueue(Customer **front, Customer **rear, int arrival_time);
Customer* dequeue(Customer **front, Customer **rear);
double calculateMean(double arr[], int n);
double calculateStdDev(double arr[], int n, double mean);
double calculateMedian(double arr[], int n);
int calculateMode(double arr[], int n);
void sortArray(double arr[], int n);

int main() {
    srand(time(NULL));

    double lambda;
    printf("Enter average number of customer arrivals per minute (λ): ");
    scanf("%lf", &lambda);

    Customer *front = NULL, *rear = NULL;
    int teller_free_time = 0;
    int service_time = 2 + rand() % 2; // Random service time: 2–3 minutes
    int total_customers = 0, served_customers = 0;
    double *wait_times = malloc(SIMULATION_TIME * sizeof(double));

    for (int minute = 0; minute < SIMULATION_TIME; minute++) {
        int arrivals = poissonRandom(lambda);
        for (int i = 0; i < arrivals; i++) {
            enqueue(&front, &rear, minute);
            total_customers++;
        }

        // Serve customer if teller is free
        if (teller_free_time <= minute && front != NULL) {
            Customer *cust = dequeue(&front, &rear);
            cust->service_start_time = minute;
            cust->service_end_time = minute + service_time;

            double wait = cust->service_start_time - cust->arrival_time;
            wait_times[served_customers++] = wait;

            teller_free_time = cust->service_end_time;
            free(cust);
        }
    }

    // Analysis
    sortArray(wait_times, served_customers);
    double mean = calculateMean(wait_times, served_customers);
    double median = calculateMedian(wait_times, served_customers);
    int mode = calculateMode(wait_times, served_customers);
    double stddev = calculateStdDev(wait_times, served_customers, mean);

    // Output Report
    printf("\n===== Bank Queue Simulation Report =====\n");
    printf("Total Customers Arrived: %d\n", total_customers);
    printf("Total Customers Served: %d\n", served_customers);
    printf("Average (Mean) Wait Time: %.2lf minutes\n", mean);
    printf("Median Wait Time: %.2lf minutes\n", median);
    printf("Mode Wait Time: %d minutes\n", mode);
    printf("Standard Deviation: %.2lf minutes\n", stddev);
    printf("Longest Wait Time: %.2lf minutes\n", wait_times[served_customers - 1]);
    printf("========================================\n");

    free(wait_times);
    return 0;
}

// Generate Poisson random number
int poissonRandom(double lambda) {
    double L = exp(-lambda);
    double p = 1.0;
    int k = 0;

    do {
        k++;
        p *= ((double) rand() / RAND_MAX);
    } while (p > L);

    return k - 1;
}

// Queue functions
void enqueue(Customer **front, Customer **rear, int arrival_time) {
    Customer *newCust = (Customer *)malloc(sizeof(Customer));
    newCust->arrival_time = arrival_time;
    newCust->next = NULL;
    if (*rear == NULL) {
        *front = *rear = newCust;
    } else {
        (*rear)->next = newCust;
        *rear = newCust;
    }
}

Customer* dequeue(Customer **front, Customer **rear) {
    if (*front == NULL) return NULL;
    Customer *temp = *front;
    *front = (*front)->next;
    if (*front == NULL) *rear = NULL;
    return temp;
}

// Analysis functions
void sortArray(double arr[], int n) {
    for (int i = 0; i < n-1; i++) {
        for (int j = 0; j < n-i-1; j++) {
            if (arr[j] > arr[j+1]) {
                double t = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = t;
            }
        }
    }
}

double calculateMean(double arr[], int n) {
    double sum = 0;
    for (int i = 0; i < n; i++) sum += arr[i];
    return sum / n;
}

double calculateMedian(double arr[], int n) {
    if (n % 2 == 0)
        return (arr[n/2 - 1] + arr[n/2]) / 2.0;
    else
        return arr[n/2];
}

int calculateMode(double arr[], int n) {
    int mode = arr[0], maxCount = 0;
    for (int i = 0; i < n; i++) {
        int count = 0;
        for (int j = 0; j < n; j++) {
            if ((int)arr[j] == (int)arr[i]) count++;
        }
        if (count > maxCount) {
            maxCount = count;
            mode = (int)arr[i];
        }
    }
    return mode;
}

double calculateStdDev(double arr[], int n, double mean) {
    double variance = 0;
    for (int i = 0; i < n; i++)
        variance += pow(arr[i] - mean, 2);
    return sqrt(variance / n);
}

Concepts Used:
C Concepts: Loops, Functions, Structs, Pointers, malloc/free, Linked Lists
Math Concepts: Poisson Distribution, Mean, Median, Mode, Standard Deviation

How to Compile:
gcc bank_queue_simulator.c -o bank_queue_simulator -lm

How to Run:
./bank_queue_simulator

Sample Input/Output:
Enter average number of customer arrivals per minute (λ): 0.5

===== Bank Queue Simulation Report =====
Total Customers Arrived: 245
Total Customers Served: 240
Average (Mean) Wait Time: 2.45 minutes
Median Wait Time: 2.00 minutes
Mode Wait Time: 1 minutes
Standard Deviation: 1.33 minutes
Longest Wait Time: 7.00 minutes
========================================


