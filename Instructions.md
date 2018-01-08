Welcome to the burp-workflows wiki!


The `burp-workflows` is an opensource tool that can be useful for those struggling with workflow testing. This tool is implemented as a plugin for the `burp-suite`, famous security tool. It's compatible with both community and Pro version of burp suite.

Here is some main features:
* Recording browser traffics in the workflow definition proccess
* Executing defined workflows with other Session-Ids
* Scripting to empower your tests
* Reusing defined test-cases in different versions or different environments of application.

Using this tool in penetration testing, you dont need anymore to login and logout with differnt users several times.

# Installation
To install this tool download the compiled version from the [Hithub Home page](https://github.com/mabdi/burp-workflows/releases). Open burp suite and goto Extender Tab and add the jar file.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/installing.PNG)

Also, you can download the sourcecode, import it to an IDE and make a Burp-suite compatible JAR file.

# Testing

We have prepared [a small web app](https://github.com/mabdi/acme-workflow) to test the app.

# Basics

What we mean when we say **Workflow**:
> A workflow is a sequence of operations that is done by multiple persons with different roles in a system, to accomplish a specific goal.

from technical perspective:
> A workflow is a sequence of requests, that is done by different users of a system.

for example a user requests to download a file, his request goes to his manager, and the manager confirms the access, then user can download the file. 

We use the name **Sequence** to the parts of a workflow that is done by a single user. Technically a Sequence is the continuous requests that is sent by a single user (single session-id) in a workflow.

In the previous example we have 3 sequences: 1. The user searches the file, and submit a request to access that 2. Manager clicks on the requests and view the detail of request and confirm the access 3. The user views the response of manager, and if it's approved, clicks on download.

Working with the burp-workflows consist of the following steps:
* First in the **Sequences** tab, define the sequences.
* Then, in the **Flows** tab, join the sequences together and make them parametric. this process is like a function definition in programming. you define a module the takes some parameters, does something and maybe returns a value.
* In the **Scenarios** tab, you define test-cases. you select a flow, set values to it parameters and save it. this tab makes your test-cases reusable.
* In the **Scripts** tab, you can make some scripts and inject them to a flow. Scripts enable you to do more advance and complicated works during the test.

# Recording Sequences
First set your browsers proxy setting to work with `Burp-suite`. Go to **Sequnces** tab. and click **New**. A dialog will appear.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/new-sequnce.png)

Enter name and description of the sequence. Then click on the **Record** button.
In the browser, start surfing (either with a logged-in or not-logged-in user). you will see that your requests are listed in the left-side List component.
Select important and main requests of the sequence and add them to the right-side list. you can use filter checkbox to avoid displaying the static files like javascript and css files.
Obviously, the order of requests is important.

for any reason, if you need to make a change and resend a request, you can edit request body in the request tab and click **resend** button.

## Base URL

In the development environments, it's common to use some patterns to distinguish the different versions of an app.

For example, the following address may be used to a version in development phase:

> http://test-me.com/app4dev/index.php

and the following to a version in testing phase:

> http://test-me.com/app4test/index.php

and maybe the following for production:

> http://test-me.com/index.php

or for alpha version:

> http://test-me.com/alpha/index.php

and beta:

> http://test-me.com/beta/index.php

as you see, the `index.php` file is the same file in various version. The part of url before the `index.php` is static in the url and will appear in all page in that version. We use the name **Base Url** to the static part of url in a version.

You can reuse test-cases that you have defined for a version, in others version easily just by changing the `base url`.

# Defining Flows

Defining flows are similar to defining functions in programming. You join sequences together and make them parametric. 

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/new-flow.png)

You inject placeholders like `§id@params§` in different parts of a request. In run-time this place holders will filled with the value of the variables.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/varianles.png)

## Variables
We have 3 types of variables.

* Parameter
* Local
* Global


The name of variables must be consist of _alphabetic_ and _numeric_ characters with _dash_ and _underscore_.( Regex: `[A-Za-z0-9\-\_]+`)

### Parameters
The parameters are the input value of a workflow and will initialize when workflow is calling. Parameters are defined in the _New-flow_ dialog in a comma separated format.

### Local variables
Local variables are initiated by received responses during a workflow running, and they are not accessible after finishing the execution.

For creating a local variable click on **Edit Requests** button on New Flow dialog. a new dialog will appear. in the new window the request of current sequence are displayed. Select a request and click on **Response** tab in right side.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/define-varianles.png)

Click on **+** button. Currently, local variable can be extracted from response body in 5 forms:
* Extract from a Hidden field. It's useful for csrf-tokens.
* Extracting from a set-cookie header. It's useful for session-IDs.
* Extracting data using CSS-Selector
* Extracting data using regex
* Image Captcha: If the response is an CAPTCHA image, you can use this type of variable. In run-time a pop-up dialog will appear and the image will displayed to user. user should write the text within image. the text that user has entered is considered as the variable value.

### Global variables
Global variables are variables that are persistent and you can use them in every workflow runs. We store these variables in database.

Defining a global variable is like defining a local variable, just check the **Global** checkbox in the pop-up window.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/define-varianles2.png)

If you define a global variable with the name **`return`** (in-case-sensitive), a global variable will made with the name of current scenario.

## Session Management
You can manage the session-id tokens that is passing in the cookie, for each sequence in a flow. You could use a static value, or derive value from a variable (parameter,local or global).

If you leave this filed empty, no action will done to managing cookie in the sequence.

# Defining a Test (Scenario)
Scenario or a Test-case is selecting a flow, initialize the parameters and execute it. It's similar to calling functions in programming.

The base URL should selected in this step.

# Scripting
If you need a complicated or advanced operations on request/responses, you can use scripting. You can write scripts and inject them in one of the following 5 spots:
* Before test start
* Before initializing a request
* After initializing a request
* After a response received
* After test finished

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/scripting.png)

Scripts can be in javascript, python or ruby. if you are using python or ruby, you must (define Jython or JRuby in Burp-suite first)[https://portswigger.net/burp/help/extender]. for using javascript no new module is needed.

For example, the following code makes a new global variable. It also uses values from local variables and parameters:

`instance.updateGlobalVariable("session-"+ instance.getParams().get("username"), instance.queryLocalVariable("cookie-login"))`

The API is not documented yet. But you can read the source code of [Flow_Running](https://github.com/mabdi/burp-workflows/blob/master/src/com/behsazan/controller/Flow_Running.java) Class and other classes and make use of their public members.

# License

TODO