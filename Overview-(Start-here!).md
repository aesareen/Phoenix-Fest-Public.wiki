# Packages and Modules
The first iteration of this program was written with the [Berkeley Data Science Module](http://www.data8.org/datascience/index.html) because I had experience with it from a course. However, knowing that you dear reader would one day turn to this program and try to use it, I made the decision in the 2022-2023 school year to [Pandas](https://pandas.pydata.org/). You don't have to have experience in Pandas in order to use this program—I sure don't—but my hope is that Pandas is one of the most popular Python packages that you might already have some familiarity with it or if you don't, you can apply what you learn to some outside projects and adventures. Below I have listed the other packages this program uses and to the best of my ability, the packages that I used in 2023. I have also attached the documentation, much of which is incredibly helpful and detailed. 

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

The Jupyter Notebook is utterly useless without the right CSV files. For privacy reasons, these CSV files have been omitted from the Github, but descriptions of each and a sample layout follow. The names follow the names in the program, but they can easily be changed if needed.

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

_Areas of the algorithm and the later coding sections that I feel can be modified and improved upon right away are marked with a :exclamation: and usually accompanied by a brief comment. 

Here is a verbal overview of every step of the scheduling process:
* For a particular session, get everyone that signed up for it
  * If the number of students who signed up for a session exceeds the maximum cap for the session, great!
    * Randomly shuffle the students and assign as many students as you can to the session
    * Take all the students who didn't get the session and assign them to a separate column called "Extras"
  * If the number of students that signed up is lower than the maximum cap, just assigned all the students that signed up to that session
 * Finally, regardless of the number of students who signed up, adjust the "Attendees" and the "Spots Left" values accordingly. 
   * `session_assign` does this process for a particular session, while `schedule` does it for an entire block

***

* Now we are getting into the functionality of `reschedule`
  * Take all the students from the "Extras" column and assign them to a new array (if there are any, which there typically are)
    * Using the email addresses of the Extra students, grab their session preferences from the main preferences CSV
 * Using these preferences, find if the student's next desired session (second, third, fourth, etc...) is full or not
   * If their desired session is already full, add them to the new "Extras" array for the next rescheduling iteration (this is called `reassign` in the program)
 * Take the difference between the two arrays (the one with all the Extras students, `peoples`, and the new extras students in `reassign`); these are the students that can be reassigned this iteration.
  * :exclamation: From here, the program is essentially an exact copy of `session_assign` with a few modifications to accommodate the fact that the table already has existing data.  _If `session_assign` is able to be changed to reflect this relatively repeat section of code in `reschedule`, that would be a good refactor._

<!-- Talk about final_schedule -->

# Parting notes
If you are able to implement improvements and they work, **please do so**. That is a golden rule throughout this program: **If you find a way to innovate it or improve performance, do it.** Just make an extra copy just in case you ever need to revert back to the original file. 