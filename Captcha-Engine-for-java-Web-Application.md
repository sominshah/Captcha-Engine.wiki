 # What is CAPTCHA?
### CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart) is a test that consists of a certain amount of symbols that the user needs to type correctly to fill in the form.
# What is the Captcha Engine Library?
### Captcha Engine is a tool that can be used in any java web application to provide captcha service. it is a very lightweight and highly flexible that can easily be customized and provide a smooth experience.
##  Technologies used in this project
### _Language java [core java, graphics2d, Font matrix, Reflection API, Gradle, Collection classes, java utility,java servlet]_
## See the source code here - [captcha Engine source code](https://github.com/sominshah/Captcha-Engine/tree/master/Captcha-Engine/captcha/engine/version/one)
### _if you want to use captcha Engine you don't need to download source code instead follow the below instructions_.
# How to use Captcha Engine in your java web application?
## following steps should be followed to use captcha engine-
**Step-1**
### Download the jar file from ## here [Download](https://github.com/sominshah/Captcha-Engine/blob/master/Captcha-Engine/WEB-INF/lib/captcha_v.1.jar)
**Step-2**
### include this downloaded jar file in your WEB-INF/lib/. folder.
**Step-3**
### add the following XML elements in your web application's deployment descriptor (web.xml). You can also modify **init-param values ** according to your need. 
    
      `<servlet> 
       <servlet-name>CaptchaEngine</servlet-name>
      <servlet-class>captcha.engine.version.one.web.CaptchaEngineWeb</servlet-class> <!-- Captcha Engine Servlet Class-->
	
	<init-param>
		<param-name>CaptchaHeight</param-name>              <!-- Captcha Height is 50 by default if you don't add this param-->
		<param-value>50</param-value>
	</init-param>

	<init-param>	
	<param-name>CaptchaWidth</param-name>                       <!-- Captcha Width is 150 by default if you don't add this param-->
		<param-value>150</param-value>
    	</init-param>


	<init-param>		
		<param-name>NumberOfFonts</param-name>              <!-- Number of fonts are 5 by default if you don't add this param-->
		<param-value>6</param-value>
	</init-param>


    	<init-param>
	<param-name>BackgroundColor</param-name>
		<param-value>Green</param-value>                 <!-- Default value of Captcha background Color is White if you don't add this param.
                                                                          Other colors can also be added like BLACK, BLUE, YELLOW, ORANGE, GRAY,CYAN-->
    	</init-param>
	<init-param>
	<param-name>FontColor</param-name>
		<param-value>Black</param-value>                 <!-- Default value of Captcha Font Color is Black if you don't add this param.
                                                                          Other colors can also be added like BLACK, BLUE, YELLOW, ORANGE, GRAY,CYAN-->
    	</init-param>
	</servlet>

    <servlet-mapping>
        <servlet-name>CaptchaEngine</servlet-name>              <!-- Url pattern for captcha-->
        <url-pattern>/captcha</url-pattern>              
    </servlet-mapping>`

**Step-4**
The below code shows, how you can get CAPTCHA on your HTML page. src value is the absolute URL of the captcha engine servlet. Which we have already added in the deployment descriptor. (web.xml)
        
                        <img src='/TestCase/captcha'>

**Step-5**
The below code shows, how you can get CAPTCHA Object in your servlet (or service) to validate captcha value entered by the user.

### import the blow package in your servlet or service code
`import captcha.engine.version.one.pojo.*;`
### Now get the Captcha Object from HttpSession.
`Captcha captcha=(Captcha) request.getSession().getAttribute("Captcha");`
### Using this Captcha Object you can easily validate the captcha value entered by the user.
`boolean captchaVal=captcha.isValid(captchaStr);  //captchaStr is the string  entered by the user, retrieved from query string.`
### **isValid** method will return true if captchaStr (string entered by the user) matches with captcha ,otherwise false;
## **Makesure you have included captcha engine's jar file while compiling your servlet(or service) class file wherever you are using it.**
## see the complete testcase [here](https://github.com/sominshah/Captcha-Engine/tree/master/Captcha-Engine)
