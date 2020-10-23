## Here we explain the detailed working of the software.

<b>This document describes the design and functionality of the software.</b>

### Environment
The implementation will be in Python and runs on all Operating Systems

### Languages and Libraries Used
We have used Python 3 along with Tkinter for making the GUI. Python libraries used were matplotlib, tkinter, numpy, re.

### Design Considerations
There are two layouts which are used in the design. First one is the initial one where you select the file and second one where all the data is displayed. The data displayed is split into two columns which makes it easier for user to comprehend. The graphs are opened in a seperate window to make sure that user can easily download or zoom them and thus make it's better use.

### Code Design Practices
The code is written using the basis of functional programming so as they can be used to avoid repetition of commands within the program. Also the code is well spaced and formatted for easier debugging for future contributors. Anycode written is well commented and explained.


### Frontend design

- <b>Initial Page</b>
<p>The initial screen when you run the code <FILE> has two buttons:-
1. Browse Files button - It opens the file directory from where you can select the corresponding file to be run
2. Run button - It runs the text analyser code for the chosen file.</p>

- <b>Second Page</b>
<p>
The screen is divided into two columns, first contains plot histogram button which is used to plot a histogram of word frequencies in a graph and below it are word statistics.</p>
<p>
The second column contains Browse Files button which you can choose to select another file and below it the Run button.
Also there is functionality for searching words by the line of their occurence which is below the Run button.</p>

### Text Analysis
- Firstly while processing the sentences we have removed all the stopwords i.e. the commonly occuring words to help in better analysis.

- The regex library of Python3 is used for finding patterns and makes code much cleaner and better. 

- After clicking on the run button, the data will be read from the chosen file and using numpy and regex libraries various statistics for words are calculated like:-
1. Total no. of words in the file
2. Total no. of sentences
3. Most frequently occuring word
4. New line \n chars in the file


### Plotting
We have plotted the frequencies of words so that it becomes easier to visualise the words and how much they are occuring rather than simply mentioning them as output which gives a shabby appearance.

See the Requirements page for the detailed information about the requirements that user has -: [Requirements](https://github.com/LordAditya/CS308-Lab3-Group-Assignment/wiki/Requirement-Specification/)

See the Queries page for the detailed information about the queries you have -: [Queries](https://github.com/LordAditya/CS308-Lab3-Group-Assignment/wiki/Queries/)