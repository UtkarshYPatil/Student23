# Student 23 - FSD-II Practical Exam

## Program 1 (E07): JSP and Servlet Student Registration Form

Folder: `Student23_P1`

Develop a basic student registration workflow using a JSP/HTML form, a servlet and a result JSP. Collect roll number, name, course, semester and city. The servlet must read the submitted values, validate required fields, store the values as request attributes and forward the request to the result JSP using RequestDispatcher.forward(). Display a confirmation page or a clear validation message.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H10): Secure a Multi-Page Web Application Using Servlet Filter and Session

Folder: `Student23_P2`

Develop a JSP/Servlet application with login, dashboard, profile and logout pages. Implement authentication with HttpSession and a servlet Filter that protects all restricted URL patterns. The filter must verify both the session and required user attributes, allow valid requests through FilterChain.doFilter(), and redirect unauthenticated users to login. Include a logout servlet that invalidates the session. Test direct URL access, expired/invalid sessions and normal authenticated navigation; explain filter lifecycle and request flow.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).
