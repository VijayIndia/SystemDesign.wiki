# SAGA pattern :

## Requirements :
      In a game we wanted to show multiple users data in a single place (in a multi-player game) and When each User data is present in a different partition.
## Problem :
    Even if one of the user's DB partition has faced partition failure ,The data might not follow ACID properties
        Ex: Consistency - Data is not consistent as some partition has failures
            Atomicity   - While maintaining Atomic writes for each partition and reverting all the other writes when a specific partition write fails is impossible
## Saga Pattern :
      ->Instead of maintaining a Single Large Transaction , we will maintain many sub transactions and when a sub transaction fails, we will do compensation instead of reverting the transaction.
      ->Compensation is like doing a cancellation , instead of reverting the previous sub-transaction.
## Advantages:
   i)The advantage is it doesn't require a lock on remote resources which is good for highly scalable environments.<br> 
  ii)It uses compensation instead of revert transaction, so it scales well.<br>
 iii)Its a good architectural choice when new Database Partitions are added over time<br>

## Disadvantages: 

## Internal Working of Saga Pattern : 
We maintain an Orchestrator and that orchestrator will take care of ()

## Reference :
https://newsletter.systemdesign.one/p/saga-design-pattern
