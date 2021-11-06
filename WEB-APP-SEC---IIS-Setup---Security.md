## Install IIS on Windows Server

1. In Server Manager, select Dashboard, and click Configure the local server-Add roles and features.

n the Add Roles and Features Wizard, on the Before You Begin page, click Next.

On the Select Installation Type page, select Role-based or Feature-based Installation and click Next

On the Select Destination Server page, select Select a server from the server pool, select the name of your computer, and click Next.

On the Select Server Roles page, select Web Server (IIS), and then click Next.

Select Include Management Tool - Add Features - Click Nest
On the Select Features page, notice the preselected features, and then click Next.

On the Web Server Role (IIS) page, click Next.

On the Select Role Services page, note the preselected role services, and then click Next.

Install the IIS default role services- which will build a static-content web server.
On the Confirm Installation Selections page, confirm your selections, and then click Install.

On the Installation Progress page, confirm that your installation of the Web Server (IIS) role and required role services completed successfully, and then click Close.

To verify that IIS installed successfully, enter the following into a web browser on your Windows 10 Workstation:

http://<IP_Address_of_your_Windows_server >

You should see the default IIS Welcome page.

 

## II. Add a Website to IIS:

 
Open IIS Manager.

For Windows Server, on the Start page click the Server Manager tile, and then click OK. In the Server Manager, click the Tools menu, and then click Internet Information Services (IIS) Manager.

In the Connections pane, right-click the Sites node in the tree under the server name, and then click Add Website.
In the Add Website dialog box, enter a friendly name for your website in the Site name box.

In the Physical path box or click the browse button (...) to navigate the file system

Browse to c:\inetpub and Make a New Folder called SEC260Site
Accept the defaults for the Bindings to have the server run on port 80
Check "Start Website Immediately" and click OK
Accept warning for duplicate binding - this means that our new site will be used instead of the default site.
From IIS Manager - Highlight Default Website and click "Stop"
Then, Highlight your new website and click "Start"