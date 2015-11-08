###Splits

Splits are identified by a split_id and a name, and each split is tied to a course_id. Splits are ordered by a distance_from_start, stored in miles. If more than one split has the same distance_from_start (as in an aid station that tracks both time in and time out), the split_order variable determines the order among the same-distance splits.

Splits may optionally be assigned elevation data, stored in feet. For consistency, elevation data is stored in terms of vert_gain_from_start and vert_loss from start, both cumulative. So, for example, if participants ascend a 2000-foot climb then drop 1500 feet and ascend another 1000 feet to a split, the vert_gain_from_start would be 3000 and the vert_loss_from_start would be 1500. If participants then climb another 1500 feet then drop 2500 feet to a second split, the vert_gain_from_start would be 4500 and vert_loss_from_start would be 3000. 

By nature, "in" and "out" splits will have identical distance_from_start, vert_gain_from_start, and vert_loss_from_start. 

The final split (i.e., the split with the largest distance_from_start) is considered the finish.

###Split Times

Split times contain indexes out to their related effort and split. The key data field is a time field, and for consistency with distance and elevation data, this is stored as time_from_start, stored in the SQL TIME() format. This data will frequently need to be converted for display purposes to time of day or to individual split times. Storing the data as time_from_start makes it relatively easy to convert in either direction and also makes the data less corruptible than the other two formats.

Because distance, elevation, and time data are all stored using a consistent "from_start" methodology, we can perform intuitive calculations such as miles/hour or vertical feet/mile on the cumulative splits. By netting out information from a prior split, we can calculate these ratios on individual splits as well.

###Efforts

An effort represents a single endurance effort by a single participant in a single event. Each effort references an event and a participant. One participant cannot have more than one effort in any given event. 

In OST Live, an effort should not be created until a participant has reported at least one splittime. This avoids the problem of "Did Not Start" efforts containing no meaningful data. DNS participants may be calculated and listed after the first split station has closed.

