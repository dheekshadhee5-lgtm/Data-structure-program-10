# Data-structure-program-10
#include <stdio.h>
#define MAX 50
Int main() {
 Int attendance[MAX];
 Int n, I, newRoll;
 Printf(“Enter number of 
students present: “);
 Scanf(“%d”, &n);
 Printf(“Enter roll 
numbers:\n”);
 For(I = 0; I < n; i++) {
 Scanf(“%d”, 
&attendance[i]);
 }
 Printf(“Attendance 
List:\n”);
 For(I = 0; I < n; i++) {
 Printf(“%d “, 
attendance[i]);
 }
 Printf(“\nEnter new roll 
number to add: “);
 Scanf(“%d”, &newRoll);
 Attendance[n] = newRoll;
 N++;
 Printf(“Updated Attendance 
List:\n”);
 For(I = 0; I < n; i++) {
 Printf(“%d “, 
attendance[i]);
 }
 Return 0;
 Enter number of students 
present: 3
Enter roll numbers:
101
102
103
Attendance List:
101 102 103
Enter new roll number to add: 
104
Updated Attendance List:
101 102 103 104
