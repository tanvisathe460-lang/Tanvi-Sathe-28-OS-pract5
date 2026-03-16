# Tanvi-Sathe-28-OS-pract5
// C program for implementation of FCFS scheduling

#include <stdio.h>

// Function to find the waiting time for all processes
void findWaitingTime(int processes[], int n, int bt[], int wt[])
{
    // waiting time for first process is 0
    wt[0] = 0;

    // calculating waiting time
    for (int i = 1; i < n; i++)
        wt[i] = bt[i-1] + wt[i-1];
}

// Function to calculate turnaround time
void findTurnAroundTime(int processes[], int n, int bt[], int wt[], int tat[])
{
    // calculating turnaround time
    for (int i = 0; i < n; i++)
        tat[i] = bt[i] + wt[i];
}

// Function to calculate average waiting and turnaround time
void findavgTime(int processes[], int n, int bt[])
{
    int wt[n], tat[n], total_wt = 0, total_tat = 0;

    // find waiting time
    findWaitingTime(processes, n, bt, wt);

    // find turnaround time
    findTurnAroundTime(processes, n, bt, wt, tat);

    printf("Processes  Burst time  Waiting time  Turn around time\n");

    // calculate total waiting and turnaround time
    for (int i = 0; i < n; i++)
    {
        total_wt = total_wt + wt[i];
        total_tat = total_tat + tat[i];

        printf("   %d ", processes[i]);
        printf("       %d ", bt[i]);
        printf("         %d ", wt[i]);
        printf("           %d\n", tat[i]);
    }

    float avg_wt = (float)total_wt / n;
    float avg_tat = (float)total_tat / n;

    printf("\nAverage waiting time = %f", avg_wt);
    printf("\nAverage turn around time = %f", avg_tat);
}

// Driver code
int main()
{
    int processes[] = {1, 2, 3};
    int n = sizeof(processes) / sizeof(processes[0]);

    int burst_time[] = {10, 5, 8};

    findavgTime(processes, n, burst_time);

    return 0;
}
