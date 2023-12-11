# `session_assign`
Even though this part of the program was described in the [Overview Page](https://github.com/aesareen/Phoenix-Fest-Public/wiki#basic-scheduling-algorithm), I decided it would be beneficial to go line-by-line and describe the purpose of the code because many of the methods in `session_assign` are fundamental to the rest of the program. Think of this section as a primer for the rest of the program; read this, and you should find navigating the methodology of the rest of the code much easier. 

```python
def session_assign(prefs_table, program_table, event_name, choice, block):
```
I think it's always useful to look at the different parameters required for a function. In this case, the parameters here are:
* `prefs_table` - The preferences table containing the student's preferences for students (it is almost always `prefs`, but if the variable name is changed, that flexibility is there).
* `program_table` - The table that contains all the information about the information for each program (same note as `prefs_table`)
* `event_name` - Given we are going to use `session_assign` in the `schedule` function later on, this parameter makes it easy to just loop through a list of every program in a block and plug it into the function
* `choice` - The specific name of the column that denotes the choice for this run of the function. For instance, if we wanted the first choice for the first block, we would input for `choice` "What is your first choice for the Academic Block?"
* `block` - The block that this specific event belongs to; 1-5. 

```python
    event_table = prefs_table.loc[
        prefs_table[choice] == event_name,
        [
            "Email Address",
            "What is your LAST name?",
            "What is your FIRST name?",
            "What grade are you in?",
            choice,
        ],
    ].sample(frac=1)
```
This part of the function filters the preferences table for all the people who chose this event for this specific choice, and then selects four columns "Email Address", "What is your LAST name", "What grade are you in" and the choice itself. 

# `final_schedule`

# `check_sessions` 

# `send_email()`