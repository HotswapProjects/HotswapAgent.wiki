 As Eclipse and Tomcat are widely used for development, I thought to try Hotswap Agent with those and finally it worked when I disabled “Auto Reload” in Tomcat modules (Note - This is not specified in quick start page of Hotswap Agent site).

I followed to below steps setup Hotswap Agent in Eclipse IDE.

**Step-1:** Install “jvm.dll” DCEVM patch in JDK

I followed the same steps which are mentioned on HotswapAgent quick start page - Install section to patch Java Hotspot(r) file in JDK 1.7_55 and download HotswapAgent.jar file.

**Step-2:** In Eclipse - Tomcat Server - Runtime Environment - JRE must be mapped to the same JRE of JDK in which DECVM is patched in step-1

![](https://raw.githubusercontent.com/skybber/HotwsapAgentWiki/master/img/EclipseSetup-01.png)

**Step-3:** Tomcat - Add "-XXaltjvm=dcevm -javaagent:<PATH>\HotswapAgent.jar" in VM Arguments

![](https://raw.githubusercontent.com/skybber/HotwsapAgentWiki/master/img/EclipseSetup-02.png)

**Step-4:** Disable “Auto Reload” in Tomcat web modules
This is most important step, otherwise you will not see power of Hotswap Agent in step-5.

![](https://raw.githubusercontent.com/skybber/HotwsapAgentWiki/master/img/EclipseSetup-03.png)

**Step-5:** Run Tomcat in Debug mode and Enjoy java coding.
When you start your server in debug mode, you should see messages like below in Eclipse Console.

![](https://raw.githubusercontent.com/skybber/HotwsapAgentWiki/master/img/EclipseSetup-04.png)


Now if you do code changes in java as well as configuration files of supported plugins (i.e. logback.xml), those would be ready for unit testing immediately without server restart.

![](https://raw.githubusercontent.com/skybber/HotwsapAgentWiki/master/img/EclipseSetup-05.png)
