Based on AWS Glue 4.0 release notes, Spark 3.3.0 & Python 3.10 are supported versions. So, I decided to setup them on my Windows system with PyCharm as my IDE. Here is the link for [AWS Glue Versions](https://docs.aws.amazon.com/glue/latest/dg/release-notes.html), I referred. And a very useful blog to setup PyCharm to use PySpark is [Vincent Doba's Blog](https://vincent.doba.fr/posts/20210124_pyspark-setup-for-intellij-idea/).

* Setting up PyCharm IDE is very simple and community version can be downloaded from [Download Pycharm - Windows](https://www.jetbrains.com/pycharm/download/#section=windows).
* Install Python 3.10 from your Windows OS installer. Open the command prompt and type python, it'll open up the installer for available python version.
  This step is very important which will help you avoid below error at the end of everything.  
         `Error: Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings`  
   Another solution is to disable the app installer as under but it didn't work for me.      
![image](https://user-images.githubusercontent.com/14906624/209061461-f9325a88-1a64-4d60-ada5-42b31016c502.png)  
* Java 8u201+/11/17 are supported by Spark 3.3, so make sure to install them using Windows OS installer. Also, keep the setup location handy to be used by JAVA_HOME environment variable. Here, is a detailed tutorial for the topic [Java on Windows install Tutorial by Cameron from TheServerSide](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-do-I-install-Java-on-Windows)  
* Follow step-by-step guide from Vincent Doba's Blog - [Pyspark setup for IntelliJ IDEA](https://vincent.doba.fr/posts/20210124_pyspark-setup-for-intellij-idea/)  
  Please note below changes for Windows -  
  > Add "pyspark==3.3.0" in requirements.txt file.  

  > Run Python venv by using ".\venv\Scripts\activate" & ".\venv\Scripts\deactivate" directly (without "source" prefix) in command prompt.  

  > In any case, if HADOOP_HOME environment variable is required, then download winutils.exe from [Git Repo - steveloughran/winutils](https://github.com/steveloughran/winutils/tree/master/hadoop-3.0.0/bin). Place it in "<local_system_path>/hadoop-3.0.0/bin/". <local_system_path> can be any accessible windows directory but the exe must be placed in "bin" folder as mentioned. However, this is not necessary as below log message is just warning.  
   `WARN Shell: Did not find winutils.exe: java.io.FileNotFoundException: java.io.FileNotFoundException: HADOOP_HOME and hadoop.home.dir are unset.`  

  > Ignore below pip upgrade warning. The upgrade may corrupt your venv setup.  
    `WARNING: You are using pip version 21.3.1; however, version 22.3.1 is available.You should consider upgrading via the 'python.exe -m pip install --upgrade pip' command.`