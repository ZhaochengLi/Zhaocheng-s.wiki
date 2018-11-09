# Plug-in program
## Editor: Zhaocheng
### date: 2018-Jul-04 &nbsp; location: Victoria
Here we are walking through the introduction to the topic of plug-in programming.

>In computing, a plug-in (or plugin, add-in, addin, add-on, or extension) is a software component that adds a specific feature to an existing computer program. When a program supports plug-ins, it enables customization. The common examples are the plug-ins used in web browsers to add new features such as search-engines, virus scanners, or the ability to use a new file type such as a new video format. Well-known browser plug-in include the Adobe Flash Player, the QuickTime Player, and the Java plug-in, which can launch a user-activated Java applet on a web page to its execution on a local Java virtual machine.<br/>

***Purposes:*** <br/>
1. to enable third-party developers to create abilities which extend an application
2. to support easily adding new features.
3. to reduce the size of an application.
4. to separate source code from an application because of incompatible software licenses.

***Mechanism:*** <br/>
The host application provides services which the plug-in can use, including a way for plug-ins to register themselves with the host application and a protocol for the exchange of data with plug-ins. Plug-ins depend on the services provided by the host application and do not usually work by themselves. Conversely, the host application operates independently of the plug-ins, making it possible for end-users to add and update plug-ins dynamically without needing to make changes to the host applications.

Programmers typically implement plug-in functionally using shared libraries, which get dynamically loaded at run time, installed in a place prescribed by the host application. HyperCard supported a similar facility, but more commonly included the plug-in code in the HyperCard documents (called *stacks*) themselves. Thus the HyperCard stack became a self-contained application in its own right, distributable as a single entity that end-users could run without the need for additional installation-steps. Programs may also implement plug-in by loading a directly of simple script files written in a scripting language like Python or Lua.



