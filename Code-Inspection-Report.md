## Code Inspection A

#### Reader: Brandon Huang
#### Recorder: Edwin Chan

#### Overview:
Code inspection of the implementation of adding Youtube video embeds and customer comments.
* models.py
* detail.html
* index.html

#### Potential Bugs & Things to Fix:
* It is hard for the admin to add video, as the system only allow for embed URL. 
* In the index.html, the textbox is too small. If the user enter a long comment will make it hard to read.
* In the admin view, the video_record show video object, which is hard to know what is that video



## Code Inspection B

#### Reader: Kuo Zhang
#### Recorder: Brandon Huang

#### Overview:
Code inspection for the implementation of customer reviews, which involves models.py, detail.html, result.html, and views.py.
* models.py
* detail.html
* result.html

#### Potential Bugs & Things to Fix:
models.py
* Under the admin view, all Review objects have the same name, and there’s no way to differentiate between them without clicking into each individually.
* Thus we should create a method that generates a name for the customer review based on the customer’s name and the review date/time. This is to make the review more readable to the admin.

detail.html
* Format the reviews so that it’s in a table (to make it easier to read)
* We don’t want to list all the reviews if there are too many to read, so maybe it’s a good idea to just choose the most recent ones to display.

result.html
* Make it so that the customer can’t submit multiple reviews for the same item. We should disable the text field once the user submits and hide the “Submit” button.
* We should also make it so that the customer can’t reset the order summary page by refreshing, so we want the page to have “memory.”