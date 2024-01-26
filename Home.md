# Packages and Modules
The first iteration of this program was written with the [Berkeley Data Science Module](http://www.data8.org/datascience/index.html) because I had experience with it from a course. However, knowing that you, dear reader, would one day turn to this program and try to use it, I made the decision in the 2022-2023 school year to [Pandas](https://pandas.pydata.org/). You don't have to have experience in Pandas to use this program—I sure don't—but my hope is that, Pandas being one of the most popular Python packages, you might already have some familiarity with it, or if you don't, you can apply what you learn to some outside projects and adventures. Below I have listed the other packages this program uses and, to the best of my ability, the versions I used in 2023. I have also attached the documentation, much of which is incredibly helpful and detailed. 

**Note**: A number of changes have been made since this program's initial construction, so to avoid warnings/failures, it is recommended to use the specific versions of Python and the packages 

* Built-in Python Packages (using Python 3.7) 
  * Math | [Documentation](https://docs.python.org/3.7/library/math.html)
  * Random | [Documentation](https://docs.python.org/3.7/library/random.html)
  * Smtplib | [Documentation](https://docs.python.org/3.7/library/smtplib.html)
  * OS | [Documentation](https://docs.python.org/3.7/library/os.html)
  * Datatime | [Documentation](https://docs.python.org/3.7/library/datetime.html)
  * Time | [Documentation](https://docs.python.org/3.7/library/time.html)
  * Email | [Documentation](https://docs.python.org/3.7/library/email.html)
 
* External Packages
  * Numpy (v. 1.21.6) | [Documentation](https://numpy.org/doc/stable/)
  * Pandas (v. 1.2.5) | [Documentation](https://pandas.pydata.org/docs/)
  * Docx (v. 0.8.11) | [Documentation](https://python-docx.readthedocs.io/en/latest/)

# CSV Files

The Jupyter Notebook is utterly useless without the right CSV files. These specific CSV files have been omitted from the GitHub for privacy reasons, but descriptions of each and a sample layout follow. The variable names follow the names in the program, but they can easily be changed if needed.

* **Phoenix Fest Audience Sign Up 2023 (Responses).csv** - What is gathered from the Google Form during the sign-up period in April. For brevity, only the first two choices from the Academic block are displayed below, but the student should have five choices for each of the five blocks (so 25 choices total). 

|         Email Address         | What is your LAST name? | What is your FIRST name? | What grade are you in? | Who is your advisory teacher? (Last name only) | Which presentation is your first choice for the Academic block? | Which presentation is your second choice for the Academic block? |
|:-----------------------------:|:-----------------------:|:------------------------:|:----------------------:|:----------------------------------------------:|-----------------------------------------------------------------|------------------------------------------------------------------|
| fcutiuba@raleighcharterhs.org |         Cutiuba         |          Fillip          |           12           |                    Pedersen                    |     8. College Applications: Inside Look & Tips for Success     |         22. Cookie Olympiad: Science Olympiad for Dummies        |


***


* **PF Program.csv** - Data for all the programs for Phoenix Fest. Includes Program Title, Category Number, Room Number, Minimum Number of Students per Room, Maximum Number of Students per Room, The Room Location (by Teacher's name), the Supervisor for the Session, and the Block & Session Name. 

|                      Program Title                      | Category | Room # | Min Cap | Max Cap | Room Teacher | Supervisor    | Block       |
|:-------------------------------------------------------:|:--------:|:------:|:-------:|:-------:|--------------|---------------|-------------|
|     RCHS Alumni Speaker: International Opportunities    |     1    |   230  |    13   |    14   |    Arcaro    | Barnett/Tomei | 1 Academics |
| Car Culture: Car Community in Raleigh & All Things Cars |     4    |   240  |    13   |    14   |     Ricci    |     Ricci     | 4 Community |

***

* **Phoenix Fest Presenters 2023.csv** - A list of all the presenters for the year, with their preferred name, last name, and Email.

|      Name      | Given Name | Family Name |             E-mail            |
|:--------------:|:----------:|:-----------:|:-----------------------------:|
|  Arnav Sareen  |    Arnav   |    Sareen   |  asareen@raleighcharterhs.org |
| Fillip Cutiuba |   Fillip   |   Cutiuba   | fcutiuba@raleighcharterhs.org |


***

* **Total Student List.csv** - A list of all the students at Raleigh Charter, with their first name, last name, grade, advisor, and email. 

| Last Name | First Name | Grade |             Email             |
|:---------:|:----------:|:-----:|:-----------------------------:|
|  Abraham  |   Tushar   |   12  | TAbraham@raleighcharterhs.org |
|  Ruffing  |   Cooper   |   12  | CRuffing@raleighcharterhs.org |


# Basic Scheduling "Algorithm"
The way that I have implemented the scheduling is incredibly basic and mechanical; it was done deliberately—it makes testing a breeze and allows you, the coder, the track the flow of people through every iteration without the relative obscureness of a complex algorithm or even a machine-learning model. 

_Areas of the algorithm and the later coding sections that I feel can be modified and improved upon right away are marked with a :exclamation: and usually accompanied by a brief comment._ 

Here is a verbal overview of every step of the scheduling process:
* For a particular session, get everyone that signed up for it
  * If the number of students who signed up for a session exceeds the maximum cap for the session, great!
    * Randomly shuffle the students and assign as many students as you can to the session
    * Take all the students who didn't get the session and assign them to a separate column called "Extras"
  * If the number of students that signed up is lower than the maximum cap, just assign all the students that signed up to that session
 * Finally, regardless of the number of students who signed up, adjust the "Attendees" and the "Spots Left" values accordingly. 
   * `session_assign` does this process for a particular session, while `schedule` does it for an entire block

***
## How `reschedule` works
* Now we are getting into the functionality of `reschedule`
  * Take all the students from the "Extras" column and assign them to a new array (if there are any, which there typically are)
    * Using the email addresses of the Extra students, grab their session preferences from the main preferences CSV
 * Using these preferences, find if the student's next desired session (second, third, fourth, etc...) is full or not
   * If their desired session is already full, add them to the new "Extras" array for the next rescheduling iteration (this is called `reassign` in the program)
 * Take the difference between the two arrays (the one with all the Extras students, `peoples`, and the new extras students in `reassign`); these are the students that can be reassigned this iteration.
  * :exclamation: From here, the program is essentially an exact copy of `session_assign` with a few modifications to accommodate the fact that the table already has existing data.  _If `session_assign` is able to be changed to reflect this relatively repeat section of code in `reschedule`, that would be a good refactor._

***
## How `final_schedule` works
* The last main assigning part of the program is `final_schedule`, which assigns everyone who didn't sign up for sessions and the people who didn't get any of their five choices
  * It calculates the discrepancy between the number of attendees in the sessions and the minimum cap and starts assigning students based on the highest discrepancy 
  * This means that hopefully, the sessions with the least number of students are the ones that receive students first, while sessions just one or two below their minimum cap are less prioritized 
    * This part of the code boasts the most convoluted section of code, which is explained in the [code snippets portion](#) 
  * :exclamation: There is a borrowed set of logic from `session_assign()` in order to assign students _Once again, refactoring this in order to reduce code duplication would be a worthwhile change_. 

***
## Explanations of other functions
That encapsulates the logic functions of the program essentially; the rest of the program is just conglomerating tables together for exportation and document creation, along with the functions for that exportation and document creation. A description of every remaining function is below, along with detailed comments in the file itself. 

* `remove_numbers()` - In 2023, numbers were introduced into the signing-up process in order to make signing up for sessions easier. However, displaying these numbers in a student's personal schedule would be confusing. So this function removes them from session names after the assigning process concludes.
* `combine()` - Takes all the tables that are generated during the scheduling and rescheduling process for the block and combines them into one table. It requires six tables: The schedule generated from the `schedule` function, the four schedules generated from the `reschedule` function, and the last schedule from `final_schedule`. 
* `combine_session()` - Very similar objective to `combine()` but just does the process for the entire Phoenix Fest program. It requires five tables, which are the five tables generated by `combine()` for each block. 
* `people_schedule()` - Takes the schedule generated by `combine()` for a block and displays what session each person has for that block. This makes generating the individual student schedules much easier later. 
* `session_one()`, `session_two()`, `session_three()`, `session_four()`, `session_five()` - Generates the Phoenix Fest assignments for their respective block
* `check_sessions()` - Generates the scores for each student once they are assigned to better understand the performance for a specific Phoenix Fest schedule. For more information on how score works, check the [code explanation for it](#).
* `individual_schedule_generate()` - Utilizing the Docx module, this function generates the individual schedules for each student. If full=True, it does this for all the students on one document. 
* `rosters_schedule_generate()` - Similar to `individual_schedules_generate()`, it generates the roster document for teachers that can then be used to take attendance during each session. All the rosters are saved to a single document. 
* `send_email()` - Simply uses `individual_schedule_generate()` to generate an email for a specific student and then uses the SMTP module in order to email them this schedule. More information on the functionality of this function and its limitations can be found in its [code explanation](#).
* `main()` - The primary function that uses the `session_one()`, `session_two()`, and other functions to generate the rosters and schedules for Phoenix Fest and output them in a single table that can then be used to generate the roster and schedule documents. 
* `main_export()` - Using the document-creation functions and the built-in Pandas data frame to CSV function, this function saves the documents and the CSVs to a folder for emailing and distribution. 


# Parting notes
If you are able to implement improvements and they work, **please do so**. That is a golden rule throughout this program: **If you find a way to innovate it or improve performance, do it.** Just make an extra copy just in case you ever need to revert back to the original file. 