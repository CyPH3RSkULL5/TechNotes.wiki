## Install IIS on Windows Server

1. In Server Manager, select Dashboard, and click Configure the local server-Add roles and features.

2. in the Add Roles and Features Wizard, on the Before You Begin page, click Next.

3. On the Select Installation Type page, select Role-based or Feature-based Installation and click Next

4. On the Select Destination Server page, select Select a server from the server pool, select the name of your computer, and click Next.

5. On the Select Server Roles page, select Web Server (IIS), and then click Next.

6 Select Include Management Tool - Add Features - Click Nest

7. On the Select Features page, notice the preselected features, and then click Next.

8. On the Web Server Role (IIS) page, click Next.

9. On the Select Role Services page, note the preselected role services, and then click Next.

10. Install the IIS default role services- which will build a static-content web server.
On the Confirm Installation Selections page, confirm your selections, and then click Install.

11. On the Installation Progress page, confirm that your installation of the Web Server (IIS) role and required role services completed successfully, and then click Close.

12. To verify that IIS installed successfully, enter the following into a web browser on your Windows 10 Workstation:

`http://<IP_Address_of_your_Windows_server >`

You should see the default IIS Welcome page.

 

## Add a Website to IIS:

 
1. Open IIS Manager.

2. For Windows Server, on the Start page click the Server Manager tile, and then click OK. In the Server Manager, click the Tools menu, and then click Internet Information Services (IIS) Manager.

3. In the Connections pane, right-click the Sites node in the tree under the server name, and then click Add Website.

4. In the Add Website dialog box, enter a friendly name for your website in the Site name box.

5. In the Physical path box or click the browse button (...) to navigate the file system

6. Browse to c:\inetpub and Make a New Folder called SEC260Site

7. Accept the defaults for the Bindings to have the server run on port 80

8. Check "Start Website Immediately" and click OK

9. Accept warning for duplicate binding - this means that our new site will be used instead of the default site.

10. From IIS Manager - Highlight Default Website and click "Stop"

Then, Highlight your new website and click "Start"