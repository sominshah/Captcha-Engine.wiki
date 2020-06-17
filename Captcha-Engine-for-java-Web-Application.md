  # What is CAPTCHA?
### CAPTCHA (Completely Automated Public Turing test to tell Computers and Humans Apart) is a test that consists of a certain amount of symbols that the user needs to type correctly to fill in the form. You can also meet different kinds of phrases, pictures or voice recordings for weak-eyed people, but no matter what type of CAPTCHA test do you fill, the most important thing is an inability to pass it by spam software. However, those deleterious programs are getting more complex and compound, so the Captcha defense system is no longer so inexpugnable and, consequently, developers try to evolve it and strengthen the “spam shield”.  [Read more](https://bestwebsoft.com/what-is-captcha-how-captcha-works-why-captcha-is-important/)
# What is the Captcha Engine Library?
### Captcha Engine is a tool that can be used in any java web application to provide captcha service. it is a very lightweight and highly flexible that can easily be customized and provide a smooth experience.
# How to use Captcha Engine in your java web application?
## following steps should be followed to use captcha engine-
**Step-1**
### Download the jar file from ## here [Download](https://github.com/sominshah/Captcha-Engine/blob/master/Captcha-Engine/WEB-INF/lib/captcha_v.1.jar)
**Step-2**
### include this downloaded jar file in your WEB-INF/lib/. folder.
**Step-3**
### add the following servlet entries in your web application's deployment descriptor (web.xml)
`     <servlet>
      <servlet-name>CaptchaEngine</servlet-name>
      <servlet-class>captcha.engine.version.one.web.CaptchaEngineWeb</servlet-class>
	
	<init-param>
		<param-name>CaptchaHeight</param-name>
		<param-value>50</param-value>
	</init-param>

	<init-param>		
		<param-name>NumberOfFonts</param-name>
		<param-value>6</param-value>
	</init-param>
	<init-param>	
	<param-name>CaptchaWidth</param-name>
		<param-value>150</param-value>
    	</init-param>
    	
	<init-param>
	<param-name>BackgroundColor</param-name>
		<param-value>Green</param-value>
    	</init-param>
	<init-param>
	<param-name>FontColor</param-name>
		<param-value>Black</param-value>
    	</init-param>
	</servlet>

    <servlet-mapping>
        <servlet-name>CaptchaEngine</servlet-name>
        <url-pattern>/captcha</url-pattern>
    </servlet-mapping>`