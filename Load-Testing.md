# Summary
We used Jmeter for our load testing. Our target is that API can handle 1000 requests per minute (in a single node backend setup. Since the API can handle more than 1000 requests/min, we determined that our API passed the test.

# Test Cases
We run the test with 100 Threads. In each thread, we create two users and perform the following operations for each user:
* User Sign Up
* User Login
* Update user account info
* View other user's profile(GetNextUserInfo)
* Like/disklike a random user
* View the list of matched users
* View matched user's profile
* Deleted account

# Bottleneck
The bottleneck for load testing is the CPU. The CPU usage was high when executing the test. The maximum thread we can run simultaneously was around 180.

# JMX File
[Link to JMX file](https://github.com/DogDatesComp4350/DogDates/blob/main/Workload-100Threads.jmx)

# Summary Report
[If you cannot see it clearly click here.](https://github.com/DogDatesComp4350/DogDates/blob/main/Summary%20Report.png)
![Summary Report](https://github.com/DogDatesComp4350/DogDates/blob/main/Summary%20Report.png)
[Link to CSV file](https://github.com/DogDatesComp4350/DogDates/blob/main/Summary%20Report.csv)

# Graph Results
[If you cannot see it clearly click here.](https://github.com/DogDatesComp4350/DogDates/blob/main/Graph%20Results.png)
![Graph Results](https://github.com/DogDatesComp4350/DogDates/blob/main/Graph%20Results.png)