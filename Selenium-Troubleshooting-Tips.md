## Configure Selenium in Intellij - Java
1. Go to selenium.dev/downloads 
2. Download the stable version
3. In Intellij go to File -> Project Strucuture
4. Select Modules -> Dependencies
5. Click + and then JARS
6. Locate the Jars downloaded from the selenium website
7. Apply and then OK
8. Check External Libraries to locate jars and JDK

***
Note: For every Java project, Selenium jars must be imported. They are located in the External Libraries of the Java project.
***

***

## Setting up a project in Eclipse with Maven and TestNG using Java

If you do not have **TestNG for Eclipse** installed on Version: 2022-06 (4.24.0) of Eclipse, you will get an error after setting up testNG dependencies in the pom.xml file. You will need to install **TestNG for Eclipse** to clear this error. Also, you will not see testNG in the wizard when working on a Maven project if it is not installed. 

To install **TestNG for Eclipse**, go to the Help menu in Eclipse and then select Eclipse Marketplace. You will need to search for testNG in the Search field. Follow the instructions to install.

***
Be careful when importing packages in java files. Eclipse will auto-complete, so pay attention when importing files manually. You don't want to include unwanted files in your java file.
***
If you get a "**[TestNG] No tests found. Nothing was run**" error in the console, this means that the @Test command is missing from the java file. You will need to include it at the top of the test function, similar to the following function below.
> ` @Test
>  public void navigateToAURL() { 
>  // navigate to the website
> 	 driver.get("http://demo-store.seleniumacademy.com/");
> `
***
In Eclipse, it is possible that when you copy the chromedriver file into the "/src/test/resources" folder, it will not be executable. You will need to make the file executable from the terminal(MacOS). 
1. Go to Finder and access the location of chromedriver file within the "/src/test/resources" folder
2. Open Terminal alongside the chromedriver location (Finder)
3. In Terminal enter chmod +x (drag chromedriver file from the location into terminal) and then press enter.
The terminal command for making chromedriver an executable file will look similar to the following:-
> chmod +x /Users/user/eclipse-workspace/chapter1/src/test/resources/drivers/chromedriver
***
~~~~

`Gundecha, Unmesh; Cocchiaro, Carl. Learn Selenium: Build data-driven test frameworks for mobile and web applications with Selenium Web Driver 3 (p. 13). Packt Publishing. Kindle Edition.`
***


***
### Tips for WebElements 

In Firefox v.102.0.1, the **Inspector** option allows you to inspect WebElements, such as the 'Email Address' field. To do this right-click inside the input field or button and then select **Inspector**. This will enable the **Inspector**.
***
