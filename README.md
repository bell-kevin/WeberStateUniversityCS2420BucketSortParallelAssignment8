# 

![1](https://github.com/bell-kevin/WeberStateUniversityCS2420BucketSortParallelAssignment8/blob/main/Screenshot_from_2023-07-20_13-16-28.png)

![2](https://github.com/bell-kevin/WeberStateUniversityCS2420BucketSortParallelAssignment8/blob/main/Screenshot_from_2023-07-20_13-21-37.png)

== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)


# prompt
Bucket Sort  
 
This project implements both a single threaded and then a multithreaded bucket sort.  Notable 
features include: 
 
• Creating and destroying child threads with a fork/join model 
• Using a mutex to manage a critical region of code to avoid race conditions 
• Create a thread pool model to distribute out work more fairly to any thread ready to work 
 
You need to complete the project by implementing the single threaded singleThreadedBucketSort() 
with these steps: 
 
• Step 1 – Copying values from the array into the buckets  
• Step 2 – Sort each bucket 
• Step 3 – Copy values from all buckets back into the original array 
 
Once this works, you should then implement a multithreaded version of this by implementing the multi threaded 
multiThreadedBucketSort().   Only Step 2’s multiThreadedBucketSort() and 
multiThreadedStep2() will utilize parallelism. 
 
The collection of buckets has been implemented for you as an array of vectors.  Thus, buckets[i][j] is the jth 
value in the ith bucket.  To put a value into an ith bucket, use buckets[i].push_back(some_value);. 
 
Instructions: 
 
Single threaded implementation: 
 
Implement a Step1(), singleThreadedStep2(), and Step3(). 
 
Step 1 – Copying values from the array into buckets.  For every item in the input array of random values, use 
basic computer integer arithmetic to determine into what jth bucket index the ith value of the array should be 
copied.   
 
People often make a mistake on the arithmetic on the first try.  For example, suppose the data has a range of 
100 numbers, 0 through 99.  Suppose also there are 4 buckets, of which each bucket gets 25 numbers.  If the 
data value is 85, then a student would assume to simply compute 85 / 25 = 3, and thus 85 would be placed into 
bucket 3, which is correct.  If the data value is 25, then 25 / 25 = bucket 1, which is correct.  If the data value is 
24, then 24 / 25 = bucket 0, which is correct.  So far so good.  Next, the person desires to compute the bucket 
range value of 25.  The person takes the high range, 99, adds 1, divides by the number of buckets (4), and gets 
25.  Again, so far so good.  The issue happens when the data range is 0 through the maximum unsigned integer.  
Here, the maximum unsigned integer is 2^32 – 1 = 4,294,967,295.  This number also has the property that all 32 
bits are set to 1.  The person takes the high range, 4,294,967,295, adds 1, and divides by the numbers of 
buckets, and wrongly gets the value 0.  This issue occurs because 4,294,967,295 + 1 = 0 in 32-bit unsigned 
integer arithmetic.  When all 32 bits are set to 1, adding another 1 to that value flips all 32 bits back to 0, and the 
33rd bit is a lost carry bit.   
 
A workaround here is to use the arithmetic: rangePerBucket = largestPossibleValue / numBuckets + 1 when 
numBuckets is greater than 1, or rangePerBucket = largestPossibleValue when  numBuckets is 1.  Then divide 
an array value by the rangePerBucket to determine which bucket this array value should go into.  Then put that 
array value into that bucket.  Note that this arithmetic can fail if numBuckets is 1, as 4,294,967,295 can once 
again wrap around to 0.  You will need an if statement to check for a numBuckets = 1 scenario. 
 
Once you have a bucket index for value, simply go to that bucket (use [] indexing), then use .push_back(value); 
 
Step 2 – Sort each bucket.  For each bucket, sort it.  A function has been provided for you to sort a bucket. 
 
Step 3 – Copying values from the array into buckets.  For every ith bucket, copy every jith item from that 
bucket into the original input array arr into successive kth elements of that array.  This logic is a bit tricky to 
write, as it requires two loops and three indexes.  Plan your code carefully.   
 
Multithreaded implementation: 
 
Keep Step1(), and Step3() as they are.  Implement the multiThreadedThreadedStep2(), and modify 
multiThreadedBucketSort() to  call it via fork/join model  
 
 
Within multiThreadedBucketSort(), after Step1() reset the global variable currentBucket to 0.   
 
Create an array of thread tracking objects (see lecture).  This array should be sized to the number of threads.   
 
Fork and create child threads that start their lifetime in multiThreadedThreadedStep2(). This requires a 
for loop, then invoking thread(), and for the first argument, passing in the function name in which the threads 
start (make sure you just give the function name multiThreadedThreadedStep2, you don’t need to give it 
the parentheses).  A second argument into thread() is optional, and is mainly useful if you want for 
debugging purposes to know which thread is doing what work.  If you want the this debugging feature, pass in 
the loop iteration variable as the second argument of thread(), and likewise modify Step2() so it has a 
parameter to accept that argument.  The returned value of each thread() call is stored in the appropriate index 
of the thread tracking object array created from the prior paragraph. 
 
After you fork the threads, create another for loop to join the threads.  For each object in the array of thread 
tracking objects, call its join() method.   
 
Thread Pool Model in multiThreadedBucketSort(): 
 
Each thread will be running independently in multiThreadedThreadedStep2().  The goal here is for each 
thread to obtain a valid bucket on which to work, sort that bucket, then loop around again to find a next valid 
bucket on which to work, etc.  Create a simple int variable for a thread’s bucket index (each thread gets its own 
variable independent from the others).  Initialize that index value to zero.  Create an infinite loop.  Inside the 
loop lock the mutex called myMutex.  Only one thread at a time can exist in this mutex code region.  Copy the 
global variable’s current working bucket index (currentBucket) into the thread’s bucket index.  Increment 
the global variable bucket index (currentBucket).  Unlock the mutex.  Check if this thread’s bucket index is 
a valid bucket index.  If it’s not, return out of the function, this thread is done as there is no work left to be 
found.  If it is valid bucket index, have this thread sort that bucket.   
 
 
Debugging: 
 
Debugging is trickier for multithreaded programs.  I strongly recommend using printf() and printing 
messages to screen to indicate the status of what your code is doing at that moment (don’t forget the \n).  The 
cout tool is awful in a multithreaded context, as its output tends to have race conditions and smear with other 
threads’ cout output. 

Here's what I've got so far:

#ifndef BUCKETSORT_HPP
#define BUCKETSORT_HPP

//Copyright 2023, Bradley Peterson, Weber State University, all rights reserved.
#include <cstdio>
#include <random>
#include <vector>
#include <string>
#include <thread>
#include <mutex>

using std::vector;
using std::string;
using std::stringstream;
using std::mutex;
using std::thread;

//*** Prototypes ***
void sortOneVector(vector<unsigned int>& bucket);
void _sortOneVector(vector<unsigned int>& arr, const unsigned int first, const unsigned int last);
unsigned int _quickSortPartition(vector<unsigned int>& arr, const unsigned int first, const unsigned int last);
void createArray();
unsigned int* getArray();
unsigned int getArrSize();
void deleteArray();
void printArray(const string& msg);
void printAllBuckets(const string& msg);
void pressEnterToContinue();
void step1();
void step2();
void step3();

//***GLOBAL VARIABLES***  (These are global as they will help with an upcoming multithreaded assignment)
unsigned int numBuckets{ 0 };
unsigned int numThreads{ 0 };
const unsigned int UINTMAX = 4294967295;
unsigned int* arr{ nullptr };
unsigned int arrSize{ 0 };
vector<unsigned int>* buckets{ nullptr };
unsigned int currentBucket{ 0 };

bool useMultiThreading{ false }; // To turn off multithreading for any debugging purposes, set this to false.


mutex ourMutex;

void step1() {
  // TODO: Iterate through all values in the array.
  // Determine which bucket an array value should go into, 
  // then assign that array value into that bucket.
  //buckets[computedBucket].push_back(arr[i]);


}

void singleThreadedStep2() {
  // Sort the bucket at currentBucket

  // TODO: Iterate numBuckets times
  // Each iteration, sort the ith bucket by using sortOneVector
  
}

void multiThreadedStep2() {
  // TODO: 
  // 
  // Set up a work unit system within an infinite while loop.
  // In a critical region of code (mutex), obtain the next 
  // bucket to sort, then increment the global buckets counter 
  // variable (it should have been previously initialized to zero).
  // After the critical region of code, see if the bucket to work on is 
  // an actual bucket and not out of bounds. If it is out of bounds,
  // return. If not, sort that bucket.


}

void step3() {
  // TODO: Copy all items out of all buckets back out to the array.
  // This requires three indexes and two loops
  // Index of which bucket you are working with
  // Index of a value in that particular bucket
  // Index of your next open spot in the output array

}

void singleThreadedBucketSort() {

  printArray("Before Step 1"); //useful for debugging small amounts of numbers.  

  step1();
  printAllBuckets("Step 1 check");

  singleThreadedStep2();
  printAllBuckets("Step 2 check");

  step3();

  printArray("After Step 3"); //useful for debugging small amounts of numbers.  
}



void multiThreadedBucketSort() {

  printArray("Before Step 1"); //useful for debugging small amounts of numbers.  

  step1();
  printAllBuckets("Step 1 check");

  // TODO:
  // Set the currentBucket global variable to 0, this tracks what bucket to work on next.

  // Create array of thread trackers
  // Launch/fork child threads on multiThreadedStep2, the goal is a bunch of "thread(multiThreadedStep2)" calls
  // Join all child threads
  // Delete array of thread trackers

  
  printAllBuckets("Step 2 check");

  step3();

  printArray("After Step 3"); //useful for debugging small amounts of numbers.  
}

// The function you want to use.  Just pass in a vector, and this will sort it.
void sortOneVector(vector<unsigned int>& bucket) {
  _sortOneVector(bucket, 0u, (unsigned int)bucket.size());
}

// A function used by sortOneVector().  You won't call this function.
void _sortOneVector(vector<unsigned int>& bucket, const unsigned int first, const unsigned int last) {
  //first is the first index
  //last is the one past the last index (or the size of the array
  //if first is 0)

  if (first < last) {
    //Get this subarray into two other subarrays, one smaller and one bigger
    unsigned int pivotLocation = _quickSortPartition(bucket, first, last);
    //printf("first: %u last: %u pivotLocation: %u\n", first, last, pivotLocation);
    _sortOneVector(bucket, first, pivotLocation);
    _sortOneVector(bucket, pivotLocation + 1u, last);
  }
}

// A function used by sortOneVector().  You won't call this function.
unsigned int _quickSortPartition(vector<unsigned int>& arr, const unsigned int first, const unsigned int last) {
  auto pivotData = arr[first];
  auto smallIndex = first;

  unsigned int temp;

  for (unsigned int index = first + 1; index < last; index++) {
    if (arr[index] < pivotData) {
      smallIndex++;
      //swap the two
      //printf("Swapping\n");
      temp = arr[smallIndex];
      arr[smallIndex] = arr[index];
      arr[index] = temp;
    }
  }
  
  //Move pivot into the sorted location
  temp = arr[first];
  arr[first] = arr[smallIndex];
  arr[smallIndex] = temp;

  //Tell where the pivot is
  return smallIndex;

}

// A function to create and load the array with random values.  The tests call this method, you won't call it directly.
void createArray() {
  arr = new unsigned int[arrSize];

  //std::random_device rd;
  //std::mt19937 gen(rd());
  std::mt19937 gen(0);
  std::uniform_int_distribution<unsigned long> dis(0, UINTMAX);

  for (unsigned int i = 0; i < arrSize; i++) {
    arr[i] = dis(gen);
  }
}

unsigned int* getArray()  {
  return arr;
}

unsigned int getArrSize() {
  return arrSize;
}

// A function to delete the array
void deleteArray() {
  delete[] arr;
}

// Print the array in hexadecimal.  Printing in hex is beneficial for the next function, printAllBuckets()
void printArray(const string& msg) {
  if (arrSize <= 100) {
    printf("%s\n", msg.c_str());
    for (unsigned int i = 0; i < arrSize; i++) {
      printf("%08x ", arr[i]);
    }
    printf("\n");
  }
}

// A function to determine how many threads to use on a given machine, depending on its number of cores
unsigned int getNumThreadsToUse() {
  unsigned int numThreadsToUse{ 0 };

  if (useMultiThreading) {
    //Find out how many threads are supported
    unsigned int threadsSupported = std::thread::hardware_concurrency();
    printf("This machine has %d cores.\n", threadsSupported);
    if (threadsSupported == 1 && numBuckets > 1) {
      numThreadsToUse = 2;
    }
    else if (numBuckets < threadsSupported) {
      numThreadsToUse = numBuckets;
    }
    else {
      numThreadsToUse = threadsSupported;
    }
    printf("For the upcoming problem, %d threads will be used\n", numThreadsToUse);
  }
  else {
    numThreadsToUse = 1;
  }
  return numThreadsToUse;
}

// A function to print the array in hexadecimal.  Hex is incredibly useful as an output over base 10/decimal.
// For example, suppose numBuckets = 2.  Then bucket 0 should have all values starting with digit 0-7, and bucket 1 should have all values starting with digit 8-f.
// Also, suppose numBuckets = 4.  Bucket = 0's first digits should be 0-3, bucket 1's first digits should be 4-7, bucket 2's first digits should be 8-b, bucket 3's first digits should be c-f
void printAllBuckets(const string& msg) {

  //Displays the contents of all buckets to the screen.
  if (arrSize <= 100) {
    printf("%s\n", msg.c_str());
    // just uncomment this code when you have arr properly declared as a data member
    printf("******\n");
    for (unsigned int bucketIndex = 0; bucketIndex < numBuckets; bucketIndex++) {
      printf("bucket number %d\n", bucketIndex);
      for (unsigned int elementIndex = 0; elementIndex < buckets[bucketIndex].size(); elementIndex++) {
        printf("%08x ", buckets[bucketIndex][elementIndex]);

      }
      printf("\n");
    }
    printf("\n");
  }
}

#endif

And here is my unit testing code:

//Copyright 2023, Bradley Peterson, Weber State University, all rights reserved. (04/2023)

#include "bucketsort.hpp"
#include <cstdio>
#include <chrono>
#include <sstream>
#include <iostream>
#include <string>

using std::stringstream;
using std::cout;
using std::cin;
using std::endl;


// A helper function to verify if the sort is correct.  The test code calls this for you.
void testSort(int testNum, int& correct, const string& sortTest, std::chrono::duration<double, std::milli>& diff) {
  double val = diff.count();
  unsigned int* arr = getArray();
  unsigned int arraySize = getArrSize();

  for (unsigned int i = 1; i < arraySize; i++) {
    if (arr[i] < arr[i - 1]) {
      printf("------------------------------------------------------\n");
      printf("SORT TEST %s\n", sortTest.c_str());

      if (val != 0.0) {
        printf("Finished bucket sort in %1.16lf milliseconds\n", diff.count());
      }
      printf("ERROR - This list was not sorted correctly.  At index %d is value %08X.  At index %d is value %08X\n", i - 1, arr[i - 1], i, arr[i]);
      printf("------------------------------------------------------\n");
      return;
    }
  }
  printf("------------------------------------------------------\n");
  printf("SORT TEST %s\n", sortTest.c_str());
  if (val != 0.0) {
    printf("Finished bucket sort in %1.16lf milliseconds\n", diff.count());
  }
  printf("PASSED SORT TEST %s - The list was sorted correctly\n", sortTest.c_str());
  printf("------------------------------------------------------\n");
  correct++;
}


void testSpeedup(int testNum, int& correct, const string& speedupName, double actualSpeedup, double speedupMinimum, double speedupMaximum) {

  if (actualSpeedup < speedupMinimum || speedupMaximum < actualSpeedup) {

    cout << "***Failed Test " << testNum << "***" << endl;
    cout << "The " << speedupName << " speedup should have been between " << speedupMinimum << "x to " << speedupMaximum << "x .The speedup was " << actualSpeedup << "x " << endl << endl;
    return;
  }

  correct++;
  cout << "Passed Test " << testNum << endl << endl;
  cout << "Testing: " << speedupName << ". The speedup was " << actualSpeedup << "x " << endl << endl;
}

bool testSmallSingleThreadedSorts() {

  int testNum = 1;
  int correct = 0;
  std::cout << "--------testSmallSingleThreadedSorts Tests--------" << std::endl;

  std::chrono::duration<double, std::milli> diff{ 0 };

  useMultiThreading = false;
  arrSize = 100;

  numBuckets = 2;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  auto start = std::chrono::high_resolution_clock::now();
  singleThreadedBucketSort();
  auto end = std::chrono::high_resolution_clock::now();
  diff = end - start;
  testSort(testNum++, correct, "2 buckets", diff); // 1
  delete[] buckets;
  deleteArray();

  numBuckets = 4;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  singleThreadedBucketSort();
  testSort(testNum++, correct, "4 buckets", diff); // 2
  delete[] buckets;
  deleteArray();

  return testNum - 1 == correct;
}


int testLargeSingleThreadedSort() {

  int testNum = 1;
  int correct = 0;
  std::cout << "--------testLargeSingleThreadedSort Tests--------" << std::endl;

  std::chrono::duration<double, std::milli> diff{ 0 };

  useMultiThreading = false;
  arrSize = 1000000;

  numBuckets = 1;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  auto start = std::chrono::high_resolution_clock::now();
  singleThreadedBucketSort();
  auto end = std::chrono::high_resolution_clock::now();
  diff = end - start;
  testSort(testNum++, correct, "1 bucket", diff); // 1
  delete[] buckets;
  deleteArray();

  numBuckets = 2;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  singleThreadedBucketSort();
  testSort(testNum++, correct, "2 buckets", diff); // 2
  delete[] buckets;
  deleteArray();

  numBuckets = 4;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  singleThreadedBucketSort();
  testSort(testNum++, correct, "4 buckets", diff); // 3
  delete[] buckets;
  deleteArray();

  return testNum - 1 == correct;
}

int testSmallMultiThreadedSorts() {

  int testNum = 1;
  int correct = 0;
  std::cout << "--------testSmallMultiThreadedSorts Tests--------" << std::endl;

  std::chrono::duration<double, std::milli> diff{ 0 };

  useMultiThreading = true;
  arrSize = 100;

  numBuckets = 2;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  auto start = std::chrono::high_resolution_clock::now();
  multiThreadedBucketSort();
  auto end = std::chrono::high_resolution_clock::now();
  diff = end - start;
  testSort(testNum++, correct, "2 buckets", diff); // 1
  delete[] buckets;
  deleteArray();

  numBuckets = 4;
  createArray();
  buckets = new vector<unsigned int>[numBuckets];
  numThreads = getNumThreadsToUse();
  printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  multiThreadedBucketSort();
  testSort(testNum++, correct, "4 buckets", diff); // 2
  delete[] buckets;
  deleteArray();

  return testNum - 1 == correct;
}

int testAll() {

  int testNum = 1;
  int correct = 0;
  std::cout << "--------testAll Tests--------" << std::endl;

  std::chrono::duration<double, std::milli> diff{ 0 };
  double baselineTime{ 9999999.0 };
  double bestMultiThreadedTime{ 9999999.0 };
  int bestMultiThreadedBuckets{ 0 };
  double bestSingleThreadedTime{ 9999999.0 };
  int bestSingleThreadedBuckets{ 0 };

  // Get the baseline, single threaded, 
  arrSize = 4000000;
  numBuckets = 1;
  createArray();
  numThreads = getNumThreadsToUse();
  buckets = new vector<unsigned int>[numBuckets];
  printf("\nStarting quick sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
  auto start = std::chrono::high_resolution_clock::now();
  singleThreadedBucketSort();
  auto end = std::chrono::high_resolution_clock::now();
  diff = end - start;
  baselineTime = diff.count();
  testSort(testNum++, correct, "4000000 items in 1 bucket with 1 thread - BASELINE", diff); // 1
  delete[] buckets;
  deleteArray();

  for (int mode = 0; mode < 2; mode++) {

    useMultiThreading = (bool)mode; // Run all tests without multithreading, then run all with multithreading.  

    for (numBuckets = 2; numBuckets <= 1024; numBuckets *= 2) {
      arrSize = 4000000;
      createArray();
      numThreads = getNumThreadsToUse();
      buckets = new vector<unsigned int>[numBuckets];
      printf("\nStarting bucket sort for listSize = %d, numBuckets = %d, numThreads = %d, number of cores = %d\n", arrSize, numBuckets, numThreads, std::thread::hardware_concurrency());
      start = std::chrono::high_resolution_clock::now();
      if (!useMultiThreading) {
        singleThreadedBucketSort();
      }
      else {
        multiThreadedBucketSort();
      }
      
      end = std::chrono::high_resolution_clock::now();
      diff = end - start;
      if (useMultiThreading && (diff.count() < bestMultiThreadedTime)) {
        bestMultiThreadedTime = diff.count();
        bestMultiThreadedBuckets = numBuckets;
      }
      else if (!useMultiThreading && (diff.count() < bestSingleThreadedTime)) {
        bestSingleThreadedTime = diff.count();
        bestSingleThreadedBuckets = numBuckets;
      }

      stringstream ss;
      ss << arrSize << " items in " << numBuckets << " buckets";
      testSort(testNum++, correct, ss.str(), diff); 
      delete[] buckets;
      deleteArray();
    }
  }

  printf("\n-----------------------------------------------------------\n");
  printf("              FINAL RESULTS                      \n");
  printf("The baseline (quicksort on 1 thread/1 bucket):  completed in %g ms\n", baselineTime);
  printf("The best singlethreaded result:     %d buckets completed in %g ms\n", bestSingleThreadedBuckets, bestSingleThreadedTime);
  if (useMultiThreading) {
    printf("The best multithreaded result:      %d buckets completed in %g ms\n", bestMultiThreadedBuckets, bestMultiThreadedTime);
  }
  printf("\n-----------------------------------------------------------\n");

  testSpeedup(testNum++, correct, "singlethreaded vs baseline", (baselineTime / bestSingleThreadedTime), 1.2, 2);
  testSpeedup(testNum++, correct, "multithreaded vs baseline", (baselineTime / bestMultiThreadedTime), 1.4, 12);
  testSpeedup(testNum++, correct, "multithreaded vs singlethreaded", (bestSingleThreadedTime / bestMultiThreadedTime ), 1.4, 8);

  printf("Note: The last two tests may fail on machines restricting to one core\n");

  return testNum - 1 == correct;
}

int main(int argc, char** argv) {

  int test = 0;
  int count = 0;

  if (argc > 1) {
    test = std::stoi(argv[1]);
  }
  switch (test) {
  case 0:
    if (testSmallSingleThreadedSorts()) count++;
    if (testLargeSingleThreadedSort()) count++;
    if (testSmallMultiThreadedSorts()) count++;
    if (testAll()) count++;

    cout << "----------------" << endl;
    cout << "Passed " << count << " out of 4 group tests" << endl;
    cout << "--End of tests--" << endl;
    return count != 4;
  case 1:
    return (testSmallSingleThreadedSorts() > 0) ? 0 : 1;
  case 2:
    return (testLargeSingleThreadedSort() > 0) ? 0 : 1;
  case 3:
    return (testSmallMultiThreadedSorts() > 0) ? 0 : 1;
  case 4:
    return (testAll() > 0) ? 0 : 1;
  }
}

My code needs to pass all the unit tests.
