# **[Swapi] People Count is off**

## **Description**

When you search the endpoint https://swapi.dev/api/people it says that there is a count of 82, when in fact there is a count of 83: There is a character with the id of 83. 

## **Replication Steps**

1. Query for the results for https://swapi.dev/api/people 

2. Note how many the “count” says there are. 

3. Query [https://swapi.dev/api/](https://swapi.dev/api/people)people/?page=9  and look at list of the final person named “Sly Moore” who is id # 82, after his information there is another person by the name of “Tion Medon” that has the id # 83. 

## **Expected Behavior**

1&2: Shows a list of people with the count of “82” at the beginning of the information. 

3: There should only be 82 people, as the count indicates. 

## **Actual Behavior**

3. There is a person with id 82 and an additional one with the id of 83. 

Attachments



## **Replicated by:**

Jair B.

## **Acceptance Criteria:**

Make the count appear accurately as 83, rather than 82. 

## **Environment**

Chrome Version: 141.0.7390.55 (Official Build) (arm64) 

## **Who is Affected**

Anyone who wants to have an accurate count of characters listed in people.

Created By
Rochelle Cummings