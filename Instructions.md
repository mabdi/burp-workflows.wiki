Welcome to the burp-workflows wiki!


The `burp-workflows` is an opensource tool that can be useful in pentesting workflows. This tool is implemented as a plugin for the `burp-suite`, famous security tool. It's compatible with both community and Pro version of burp suite.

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

# Basics

What we mean when we say **Workflow**:
> A workflow is a sequence of operations that is done by multiple persons with different roles in a system, to a accomplish a specific goal.

more technically:
> A workflow is a sequence of requests and responses, that is done by different users of a system.

for example a user request a file download, his request goes to his manager, and manager confirm the access, then user can download the file. 

We use the name **Sequence** to the parts of a workflow that a single user do. technically a Sequence is the continuous request that is sent by a single user (single session-id) in the workflow.

In the previous example we have 3 sequences: 1. The user searches the file, and submit a request to access that 2. Manager clicks on the requests and view the detail of request and confirm the access 3. The user views the response of manager, and if it's approved, clicks on download.

Working with the burp-workflows consist of the following steps:
* First define sequences in the **Sequences** Tab.
* Then, in the **Flows** tab, join the sequences together. make them parametric. this process is like a function definition in programming. you define a module the takes some parameters, do something and maybe return a value.
* In the tab **Scenarios**, you define test-cases. you select a flow, set values to it parameters and save it. this tab makes your test-cases reusable.
* In the tab **Scripts**, you can make some scripts and inject them in the a flow. Scripts enables you to do more advance and complicated works during the test.

# Recording Sequences
First set your browsers proxy setting to work with `Burp-suite`.
Goto **Sequnces** tab. and click **New**. A dialog will appear.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/new-sequnce.png)

Enter name and description of the sequence. Then click on the **Record** button.
In the browser, start surfing with a logged-in user and do the workflow steps with that user. you will see that your requests are listed in the left-side List component.
Select important and main requests of the sequence and add them to the right-side list. you can use filter checkbox to avoid displaying the static files like javascript and css files.
Obviously, the order of requests is important.

for any reason, if you need to make a change and resend a request, you can edit request body in the request tab and click **resend** button.

## Base URL

In the development environments, it's common to use some patterns to distinguish the different version of a app.

For example, the following address is used to version in development phase:

> http://test-me.com/app4dev/index.php

and the following is used to the version in testing phase:

> http://test-me.com/app4test/index.php

and maybe the following for production:

> http://test-me.com/index.php

or for alpha version:

> http://test-me.com/alpha/index.php

and beta:

> http://test-me.com/beta/index.php

as you see, the `index.php` file is the same file in various version. The part of url before the `index.php` is static in the url and will appear in all page in that version. We use the name **Base Url** to the static part of url in a version.

You can reuse test-cases that you have defined for a version, in others version just by changing the `base url` of tests.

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
The parameters are the input value of a workflow and will initialize when workflow is calling. Parameters are defined in New-flow dialog in a comma separated form.

### Local variables
Local variables are build during a workflow running, and they are not accessible after finishing the execution.

For creating a local variable click on **Edit Requests** button on New Flow dialog. a new dialog will appear. in the new window the request of current sequence are displayed. Select a request and click on **Response** tab in right side.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/define-varianles.png)

Click on **+** button. Currently, local variable can be extracted from response body in 5 forms:
* Extract from a Hidden field. It's useful for csrf-tokens.
* Extracting from a set-cookie header. It's useful for session-IDs.
* Extracting data using CSS-Selector
* Extracting data using regex
* Image Captcha: In the responses with image data, you can use this type of variable. In run-time a pop-up dialog will appear and the image will displayed to you. you should write the text within image. the text you have entered considered as a variable.

### Global variables
متغیرهای محلی متغیرهایی هستند که بصورت عمومی در همه ورک فلو ها استفاده می شوند. این متغیرها در دیتابیس ذخیره می شوند. 
برای ساخت یک متغیر سراسری مانند متغیرهای محلی باید اقدام شود. در پنجره ساخت متغیر باید گزینه Global انتخاب شود.
اگر نام یک متغیر گلوبال مقدار ثابت return بدون حساسیت به بزرگی و کوچکی باشد بصورت یک متغیرمحلی با نام سناریو ذخیره خواهد شد.

![](https://raw.githubusercontent.com/mabdi/burp-workflows/master/wiki-files/define-varianles2.png)

## Session Management
شما می توانید مقدار سشن آیدی که در توکن رد وبدل می شود را برای هر سکونس در ورک فلو تعیین کنید.
شمای می توانید مقدار ثابت برای آن وارد کنید، یا نام یک متغیر (پارامتر یا محلی یا عمومی) وارد کنید تا در زمان اجرا بصورت خودکار مقداردهی شود.
اگر این مقدار خالی باشد در هنگام اجرا اقدامی روی مقدار توکن انجام نمی شود و مانند سایر بخش های درخواست رفتار می شود.

# Deining a Test (Scenario)
سناریو یا تست کیس استفاده از فلو هایی است که در مرحله قبل ساختیم.
یعنی به پارامترهای ورودی آن مقدار می دهیم و آن را اجرا می کنیم.
همچنین بیس یوآرال آن را می توانیم انتخاب کنیم تا تست کیس روی نسخه های مختلف برنامه اجرا شود.

# Scripting
اگر نیاز به پردازش یا عملیات پیچیده تری روی درخواست ها و پاسخ ها دارید، می توانید از بخش اسکریپت نویسی استفاده کنید.
شما می توانید اسکریپت هایی بنویسید و در 5 نقطه از اجرای یک تست آنها را تزریق کنید:
- قبل از شروع تست
- قبل از مقداردهی به پارامترهای یک درخواست
- بعد از مقداردهی به پارامترهای یک درخواست
- بعد از دریافت پاسخ 
- بعد از پایان تست

اسکریپ ها میتوانند به زبان های جاوااسکریپت، پایتون یا روبی باشند.
برای استفاده از پایتون و روبی باید ماژول های Jython یا JRuby را به برپ معرفی کنید.
ولی برای اسکریپت نویسی به زبان جاوااسکریپت نیاز به اضافه کردن ماژول جدیید نیست.

برای مثال می توانید با استفاده از قطعه کد زیر یک متغیر گلوبال تعریف کنید:

instance.updateGlobalVariable("session-"+ instance.getParams().get("username")
		, instance.queryLocalVariable("cookie-login"))

قعلا API این بخش مستند سازی نشده است. ولی شما می توانید با مراجعه به سورس کد و مشاهده کد https://github.com/mabdi/burp-workflows/blob/master/src/com/behsazan/controller/Flow_Running.java
و سایر کلاس ها به توابع پابلیک آنها دسترسی داشته باشید.


# License