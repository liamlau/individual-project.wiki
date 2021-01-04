To implement this algorithm, I was given pages 37-42 of _The Stable Marriage Problem_ by Dan Gusfield and Robert W. Irving.

Below is the approach I took to implement it into my application.

<hr>

## Learning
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
```
// initialisation (same as hospital-oriented)
assign each resident to be free;
assign each hospital to be totally unsubscribed;

while (some resident r is free) and (r has a nonempty list) {
    h := first hospital on r's list    // r "proposes" to h
    if h is full subscribed {
        r' := worst resident provisionally assigned to h
        assign r' to be free
    }
    provisionally assign r to h;
    if h is then fully subscribed (after assigning r to h) {
        s := worst resident provisionally assigned to h;
        for each successor s' of s on h's list {
            remove s' and h from each other's lists
        }
    }
}
```

## Implementation Strategy
##### Hospital-Oriented Algorithm
This is an example of the Extended Gale-Shapley matching algorithm, or EGS:
```
set each person to be free
while some man m is free do
    w = first woman on m's list
    if w is engaged to m' then
        set m' to be free
    assign m and w to be engaged
    for each successor m'' of m on w's list do
        delete m'' from w's preference list and w from m''s preference list
```
Using this as a base, I can deduce that the Hospital-Oriented version of the Hospital/Residents Algorithm will use the same initial base class as the normal Gale-Shapley algorithm, with the added point of matches being **many-to-one** as opposed to **one-to-one**.

To fix this, I may just have the base class implement matches as a list, so that in the case of basic, stable-marriage Gale-Shapley, only one element will be in this list, whereas for the hospital-oriented matching algorithm, more than one agent will be in this list.

##### Resident-Oriented Algorithm
This algorithm uses the same idea of EGS, however it does things "backwards", resulting in a matching that favours residents, as opposed to favouring residents.

The initial base class will be the same, and the algorithm will be implemented as specified by the pseudocode.