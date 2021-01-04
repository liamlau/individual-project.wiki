To implement this algorithm, I was given pages 37-42 of _The Stable Marriage Problem_ by Dan Gusfield and Robert W. Irving.

Below is the approach I took to implement it into my application.

<hr>

## Learning
In order to implement the algorithm, I first need to understand it. To do this, I will read the pages detailing how the algorithm functions, taking notes along the way, then do a worked example to ensure I understand.

#### Algorithm Notes
##### General Notes
- Each member of one set (the hospitals) has one or more places to fill
- Each hospital therefore seeks to be matched, under the appropriate stability criterion, with a number of residents not exceeding its number of available places
- The total number of places **does not** necessarily equal the total number of residents
- Any member of either set can declare one or more members of the other set as unacceptable
- There are two versions of the algorithm: a **hospital-oriented algorithm** and a **resident-oriented algorithm**

##### Matching Criteria
- A **mapping** is a (partial) mapping from the set of residents to the set of hospitals in which the number of residents mapped to a particular hospital does not exceed the number of places at that hospital
- A matching is **unstable** if there is a resident *r* and hospital *h* such that **all** of the following hold:
  - h is acceptable to r and r to h (both resident and hospital find each other acceptable)
  - either r is unmatched, or r prefers h to his assigned hospital
  - either h does not have all its places filled in the matching, or h prefers r to at least one of its assigned residents
  - **In other words: a matching is unstable if:**
    - for any hospital's acceptable residents, if they likewise find that hospital acceptable, then if that resident is either unmatched, prefers the current hospital to their assigned hospital, h still has places to fill, or this resident is a better fit than one of the hospital's current residents, **then the matching is unstable**

##### Hospital-Oriented Algorithm
```
// initialisation
assign each resident to be free;
assign each hospital to be totally unsubscribed;

while (some hospital h is undersubscribed) and (h's list contains a resident r not provisionally assigned to h) {
    r := first such resident on h's list;
    if r is already assigned, say to h' {
        break the provisional assignment of r to h'
    }
    provisionally assign r to h;
    for each successor h' of h on r's list {
        remove h' and r from each other's lists
    }
}
```

##### Resident-Oriented Algorithm

#### Worked Example

## Implementation Strategy