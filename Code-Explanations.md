# `session_assign`
Even though this part of the program was described in the [Overview Page](https://github.com/aesareen/Phoenix-Fest-Public/wiki#basic-scheduling-algorithm), I decided it would be beneficial to go line-by-line and describe the purpose of the code because many of the methods in `session_assign` are fundamental to the rest of the program. Think of this section as a primer for the rest of the program; read this, and you should find navigating the methodology of the rest of the code much easier. 

```python
def session_assign(prefs_table: pd.DataFrame, program_table: pd.DataFrame, event_name: str, choice: str, block: int) -> pd.DataFrame:
```
I think it's always useful to look at the different parameters required for a function. In this case, the parameters here are:
* `prefs_table: pd.DataFrame` - The preferences table containing the student's preferences for students (it is almost always `prefs`, but if the variable name is changed, that flexibility is there).
* `program_table: pd.DataFrame` - The table that contains all the information about the information for each program (same note as `prefs_table`)
* `event_name: str` - Given we are going to use `session_assign` in the `schedule` function later on, this parameter makes it easy to just loop through a list of every program in a block and plug it into the function
* `choice: str` - The specific name of the column that denotes the choice for this run of the function. For instance, if we wanted the first choice for the first block, we would input for `choice` "What is your first choice for the Academic Block?"
* `block: int` - The block that this specific event belongs to; 1-5. 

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
This part of the function filters the preferences table for all the people who chose this event for this specific choice, and then selects four columns "Email Address", "What is your LAST name", "What grade are you in" and the choice itself. The `sample(frac=1)` simply shuffles the table, with `frac=1` meaning we want to do so with 100% of the total values.

```python
  max_cap = program.loc[
        (program_table["Category"] == block)
        & (program_table["Program Title"] == event_name),
        "Max Cap",
    ].item()
```
All the max caps for this particular session are in the `programs` table. It also takes into account the block, as Phoenix Fest has had sessions that share the same name across multiple blocks before—never can be too safe! The next block of code does the same for the minimum cap. 

```python
    if len(event_table.index) <= max_cap:
        # Just assign everyone who wanted the session if enough spots are available
        roster = np.append(roster, event_table["Email Address"])
```
A very simple if-statement is essentially at the heart of the scheduling of the entire program. Anti-climatic, I know, but from doing this for two years, it's weird how effective it is. If the number of people who want the session ( `len(event_table.index)` ) is less than the maximum cap, we can allocate all of them. Simply add all of their email addresses to the roster list, thus finishing the assignment for that session.

```python
 else:
        # If there are too many people to assign, just assign as much as possible and save the rest to extra
        roster = event_table[:max_cap]["Email Address"].to_numpy(dtype=str)
        extra = event_table[max_cap : len(event_table.index)]["Email Address"].to_numpy(
            dtype=str
        )
```
The other scenario is a bit more tricky. If more people want the session than spots available, we take as many of them as possible and assign them to the session. We randomized the table earlier, so shouldn't create bias based on the time of sign-up. Everyone else who unfortunately wasn't in this sign-up is assigned to the extras list, which allows us to conglomerate them into the next session sign-up. 


```python
   data = {
        "Event Name": event_name,
        "People": [roster],
        "Min Cap": min_cap,
        "Max Cap": max_cap,
        "Attendees": len(roster),
        "Spots Left": max_cap - len(event_table.index),
        "Extras": [extra],
    }
    return pd.DataFrame(data)
```
I won't explain this block of code for the other sections, but given how prevalent it is for the entire program, it merits some quick explanation. `data` is a dictionary with the column names as the keys and the list / NumPy Array as the key for the respective key. The final line of code just takes this dictionary and converts it to a Data Frame. Done! 


# `final_schedule`
Coming Soon (maybe)

# `check_sessions` 
Coming Soon (maybe)

# `send_email()`
Coming Soon (maybe but more maybe than the other two maybes)