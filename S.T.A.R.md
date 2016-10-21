# Remove code frequency
## Situation: All repositories used similar quering logic to database.
##  Task: ### Use class abstraction which implement repeatable code in general.
## Action: I decided to create SqlCommandWrapper, where repeatable methods are implemented and Parser which convert input                      data from database to some model.
## Results: Convenient and clear repositories using.  

# Make user interface more convenient
## Situation: At main form as result at some action should have been created many other forms.For better usebility, they should be created one over others.
## Task: Solve tis problem without creating new obsessive forms.
## Action: I use such container as FlowLayoutPanel , which contain needed panels ,and swap them using methods SetChildIndex.
## Results: Compacted and functional powerful interface.


