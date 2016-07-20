You can force any login that is made through CAS to be interrupted by PWM by using a "checkAll" method within PWM. If any "force" options are selected within PWM then these items will be checked and the user, before going on to their destination, will have to update their information.

#Requirements:
PWM setup using CAS SSO for Login, refer to old Admin guide to setup PWM for SSO using clearPass. If you use a database to store PWM information then you can setup a 2nd instance of PWM for this method specifically. One instance would be public /pwm for manual login and another instance at /policy used for sso interruption.

##Create a new JSP Page
Under cas/WEB-INF/view/jsp/default/ui create a new page, for example, myserviceInterruptView.jsp . Within that page simply add the below. "application.domain.com" is your application that is registered in CAS as an authorized service.

    <%
    String redirectURL=
    "https://pwm.domain.com/pwm/private/CommandServlet?processAction=checkAll&forwardURL=https%3A%2F%2Fapplication.domain.com%2Flogin%2Fdefault.php?"+request.getParameter("ticket") ;
    response.sendRedirect(redirectURL);  
    %>

##Modify Default Views
Under cas/WEB-INF/classes/default_views.properties add your new page that you created, for example

>myserviceInterruptView.(class)=org.springframework.web.servlet.view.JstlView  
>myserviceInterruptView.url=/WEB-INF/view/jsp/default/ui/myserviceInterruptView.jsp

##Modify login-webflow.xml
Under cas/WEB-INF/ edit login-webflow.xml 

###change "generateServiceTicket"> block

From
>transition on="success" to ="warn"

To
>transition on="success" to ="checkPWMPolicy"

###Create a new section using the above new name
Note: The URL is not encoded like in the jsp page.

    <action-state id="checkPWMPolicy">
        <evaluate expression="flowScope.service.id" />
            <transition on="https://application.domain.com/login/default.php" to="myappPWMCheck" />
            <transition on="" to="warn" />
    </action-state>

###Create end-state for new action
    <end-state id="myappPWMCheck" view="myserviceInterruptView" />