``  # What is CAPTCHA?
### CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart) is a test that consists of a certain amount of symbols that the user needs to type correctly to fill in the form.
# What is the Captcha Engine Library?
### Captcha Engine is a tool that can be used in any java web application to provide captcha service. it is a very lightweight and highly flexible that can easily be customized and provide a smooth experience.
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
	Add the following code in your servlet (or service) where you want to get Captcha Object to verify the captcha value given by the user.

`import captcha.engine.version.one.pojo.*;
// ...

public class ServletName extends HttpServlet
{
public void doGet(HttpServletRequest rq,HttpServletResponse rs)
{
try
{
Captcha captcha=(Captcha) rq.getSession().getAttribute("Captcha");
String captchaStr=rq.getParameter("captcha");

System.out.println("Captcha Value: "+captchaStr+" "+captcha.isValid(captchaStr));
boolean captchaVal=captcha.isValid(captchaStr);
if(captchaVal)
{
// captcha value entered by user is valid 
//do some thing
}else
{
// captcha value entered by user is invalid 
//do some thing
}
/* Some other code */
`

See the Testcase [here](https://github.com/sominshah/Captcha-Engine/tree/master/Captcha-Engine)
Done!


