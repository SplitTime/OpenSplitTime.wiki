At an event like Hardrock, split times will come in batches from one aid station at a time. In my dreams, the dialog sounds something like this:

“Silverton, this is Putnam.”

“Putnam, Silverton, go ahead.”

“I have 6 runners to report.”

[Silverton operator pulls up data entry screen and enters “Putnam” in the first field. After typing enough a couple of characters (“Pu”) the system should auto-fill the field with “Putnam.” The operator hits Tab or Enter to move to the Bib # field.]

“Ready to copy runner times.”

“Runner 133, time in 20:33, time out 20:35, pacer in, pacer out. Runner 46, time in 20:35, time out 20:45, pacer in, pacer out. Runner 112, time in 20:36, time out 20:36, no pacer. How do you copy?”

[The operator enters each of these times and moves them to the provisional cache as they come in. Errors or potential errors will be detected and highlighted, both when entered and after being moved to the cache. The operator should have to enter the aid station name only once, and that field should be persistent until provisional data is dumped to the DB or it is changed manually by the operator. Moving data to the cache should clear the bib #, time in, time out, pacer in, and pacer out fields, and should move the cursor back to the bib # field.]

“Good copy on three runners, Putnam. Go ahead.”

“Runner 158, time in [unintelligible] out 21:20, pacer in, pacer out. Runner [unintelligible]5, time in 21:15, time out 21:16, no pacer. Runner 29, time in 21:33, time out 21:40, pacer in, pacer out. How copy?”

[The operator needs to be able to enter the data he can understand and put it in the provisional cache so he can move on to the next runner. Maybe we use a character like an asterisk or question mark to designate unintelligible data? It would be nice if the operator could enter, in the case of the fifth runner in the above example, “*5” and then dump it to the cache, so that he has the available information for reference when he checks back to clear up the error. Likewise, a blank field should be flagged and allowed to go to cache, but not rejected, as that would gum up the data entry process.]

“Putnam, this is Silverton. I didn’t copy the time in for runner 158. Could you repeat?”

[The operator now clicks the “Edit” button next to runner 158 in the provisional cache, bringing the runner’s data back to the top of the entry screen.]

“Runner 158 was in at 21:20.”

“OK Putnam, so both in and out at 21:20?”

“That’s affirmative.”

“Got it.”

[Silverton operator moves the data back to provisional cache. I would keep the provisional cache sorted by aid station (normally all data in the cache would be from just one aid station, but it’s possible there might be batches from multiple aid stations in the cache) and then by time in, since that’s how they will be reported.]

“Putnam, I also did not copy the runner number ending in ‘5’ who was in at 21:15.”

[Silverton operator clicks on the “Edit” button for that entry in the cache, moving its data to the top half of the screen.]

“Silverton, this is Putnam. That runner was number 125, repeat 125.”

“Copy that.”

[Silverton operator makes the change, but it is flagged as a possible error. Auto-lookup information at the top of the screen shows runner 125 was through Putnam earlier that day.]

“Uh, Putnam, this is Silverton. We show runner 125 was through your station at 16:30, repeat, we show 125 in and out of Putnam at 16:30 this afternoon.”

“OK, stand by Silverton.”

[Pause for dramatic effect]

“OK Silverton, that our fault. That runner is actually 175, repeat, runner 175 was in at 21:15 and out at 21:16 with no pacer. Poor handwriting on our end. Sorry about that.”

[Silverton operator makes the change and no errors are flagged.]

“Copy runner 175, Putnam. Thank you.”

“Thank you, Silverton. No further runners to report at this time. This is Putnam standing by.”

“Silverton standing by.”

It occurs to me that the operator should be able to do this whole process with one hand on a numeric keypad, if desired, using just the numbers and the asterisk for input, and using Enter to move to the next field. That would leave the left hand free to operate a radio mic. Pacer In and Pacer Out perhaps could be toggled with any single keypress, or maybe use 1 for on and 0 for off. From the Pacer Out field, the Enter key would visibly highlight (but not click) the “Move to Cache” button. Another press of “Enter” clicks the Move to Cache button, clears the fields (except for the Aid Station field), and moves the cursor back to the Bib # field. I know this would be a little non-standard, and maybe too hard to implement on the various browsers. Of course, other standards like Tab/Shift-Tab to move forward/backward and mouse clicks should work as well. If the operator had to use his mic hand to press “Tab” with his pinky and the other hand on the keypad, that would be fine too. But I really don’t want them being forced to fumble with a mouse or trackpad while data is coming in fast and furious.

Note that times at Hardrock come in time-of-day, military time, so we’ll have to convert to elapsed times for storage. The system will need to be smart enough to figure out elapsed time conversions, even when runners in the same batch might be on either side of midnight, or might have time in 23:55 and time out 00:05. Should be able to figure this out with a combination of algorithms and, if necessary, operator prompting. We should also have an option to allow time to be entered time-of-day AM/PM-style (probably not critical), or simply by elapsed time.