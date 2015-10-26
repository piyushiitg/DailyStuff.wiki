Python soup: documentating your python code
Why document our Python code?

It is more like the question: "why use logging?" (Please see this post for logging in python.) If you are not planning to maintain your code for eternity or until you switch to another role or until the code is replaced by something else, whichever comes first, some one else will eventually maintain the software you are writing now. And to maintain the code, they will need to bug fix or improve the code to allow newer business cases. At that point they will need to understand at least a tiny bit of your code. If you do not plan on being available to do that, please document your code. Now, writing a separate user manual, administration manual, and an UML based architecture document are all good things and should be written. But there should still be some pointers within the code to link them to. Moreover, a lot of maintainers will just read the code instead of going through architecture documents. So, it would be nice to put something informative in it. Also, you get to cross link code with such information using PythonDoc, which is something I just love.

What to put document in our code?

A note: however long you write your PythonDoc comments, please always use standard coding practices like camel-casing your variable/function/class names, proper formatting (use something like checkstyle to ensure it), link with wiki/jira whenever you can (you may want to use fisheye to link your git commits with jira issues in the easiest way). Also use checkstyle to ensure the functions/classes are not made overly complex, the simplest code is what maintainers would want. These all make sure your code is readable. The following are two very nice style guide for python:
Original Python style guide: http://www.python.org/dev/peps/pep-0008/
Google Python style guide: http://google-styleguide.googlecode.com/svn/trunk/pyguide.html

A python developer should always comment the following component:
Modules: If you have more than one class in a module, I do very rarely, the module needs an introduction on what classes are to be expected in it.
Classes: Put a single line comment on what this class does, in general. This sets the background for the user.
Functions: This is the most important because this is the one a maintainer is likely to read all the time.
Variables: While you make the camel-case variable names very specific for its job, notes are very useful, specially for arrays, maps, etc.

Ok, how do we document our code?

Let's document a very easy class to make it hands-on experience. (The comments are printed in bold for easy viewing.) What this class is not important. What we should note is that, every function is documented using multi-line comments the clearly outline its purpose, argument, what it returns, and what exceptions it can raise. Although, I used simple Exceptions everywhere, it is nicer to have an Exception hierarchy and raise appropriately to make it look neat.

# Excerpts from file Process.py
 __author__ = 'Your name'
__email__ = "Your email"

import subprocess

class Process:
    """
    Process module that abstracts subprocess library functions for easy use with a process status object.
    """    
    def launch(self, status):
        """Launch the process from status.

        Args:
            status: ProcessStatus that has the command to run.

        Returns:
            None.

        Raises:
            Exception: if status is None.
        """        status.process = subprocess.Popen(status.command.split(' '))
        status.started(status.process.pid)
        
    def kill(self, status):
        """Launch the process from status.

        Args:
            status: process status that has the command to run.

        Returns:
            None.

        Raises:
            Exception: if status is None.
        """        status.process.kill()
        status.killed()
        
    def terminate(self, status):
        """
        Terminate the running process from status.
        
        Args:
            status: ProcessStatus that has process pid to kill.

        Returns:
            None.

        Raises:
            Exception: if process has not started yet.
        """        status.process.terminate()
        status.killed()

    def waitToFinish(self, status):
        """
        Wait for the process to finish and return exit code.

        Args:
            status: ProcessStatus that has the reference to the process pipe.

        Returns:
            None.

        Raises:
            Exception: if process has finished already or has not started yet.
        """        status.finished(status.process.wait())


How does one find the document?

One can use the dir() function in python to find variables and functions of a class. But we shall run help on a class to find out its document. Some examples are below (outputs are bold, input commands are not):
 
Python 2.7.2 (default, Jun 12 2011, 15:08:59) [MSC v.1500 32 bit (Intel)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>> from Process import Process
>>> dir (Process)
['__doc__', '__module__', 'check', 'kill', 'launch', 'terminate', 'waitToFinish']
>>> help (Process)
Help on class Process in module Process:

class Process
 |  Process module that abstracts subprocess library functions for easy use with a process status object.
 |
 |  Methods defined here:
 |
 |  check(self, status)
 |      Check status of the process.
 |
 |      Args:
 |          status: ProcessStatus that has the process pipe.
 |
 |      Returns:
 |          None.
 |
 |      Raises:
 |          Exception: if process has not started yet.
 |
 |  kill(self, status)
 |      Launch the process from status.
 |
 |      Args:
 |          status: process status that has the command to run.
 |
 |      Returns:
 |          None.
 |
 |      Raises:
 |          Exception: if status is None.
 |
 |  launch(self, status)
 |      Launch the process from status.
 |
 |      Args:
 |          status: ProcessStatus that has the command to run.
 |
 |      Returns:
 |          None.
 |
 |      Raises:
 |          Exception: if status is None.
 |
 |  terminate(self, status)
 |      Terminate the running process from status.
 |
 |      Args:
 |          status: ProcessStatus that has process pid to kill.
 |
 |      Returns:
 |          None.
 |
 |      Raises:
 |          Exception: if process has not started yet.
 |
 |  waitToFinish(self, status)
 |      Wait for the process to finish and return exit code.
 |
 |      Args:
 |          status: ProcessStatus that has the reference to the process pipe.
 |
 |      Returns:
 |          None.
 |
 |      Raises:
 |          Exception: if process has finished already or has not started yet.>>> help (Process.launch)
Help on method launch in module Process:

launch(self, status) unbound Process.Process method
    Launch the process from status.

    Args:
        status: ProcessStatus that has the command to run.

    Returns:
        None.

    Raises:
        Exception: if status is None.
>>>

How do we generate the HTML documents?

While this command line output is very helpful in using the module/class on the fly, an HTML document cross-linked with source code helps in re-development and bug-fixing because it makes reading and finding code in a very easy manner.

To generate an HTML document from python source codes like the one we produced, we can use a third party tool like epydoc. Download the software from epydoc.sourceforge.net, install it, and run the python tool named epydoc.pyw from your python-dir/Scripts.

Click browse and add the Process.py file (actually, add every python file this way). Then click "Start" and it will generate a set of HTML files for you, all nice and cross-linked. You can save the project as a .prj file to open and run later when you have modified the PythoDoc in .py files.

As examples, I have added two screen shots here on HTML document and linked code, respectively.

The HTML document with sidebar menu. 


The linked source code as part for document: 
