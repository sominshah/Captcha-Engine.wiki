
# 🔐 Captcha Engine (Java)

## What is CAPTCHA?

**CAPTCHA** stands for _Completely Automated Public Turing test to tell Computers and Humans Apart_.  
It is a security feature used to prevent bots from interacting with web forms by asking users to type characters from a distorted image.

---

## ⚙️ What is the Captcha Engine Library?

`Captcha Engine` is a lightweight, pluggable Java library that provides customizable CAPTCHA services for servlet-based web applications.

- ✅ Plug-and-play JAR file – no source code required  
- 🎨 Highly customizable – size, fonts, background, font colors  
- 🧩 Easy integration via `web.xml`  
- 💡 Stateless and session-safe design

---

## 💻 Technologies Used

- **Language:** Java  
- **APIs & Libraries:** Graphics2D, Font Matrix, Reflection API, Java Collections, Servlet API, Gradle

---

## 🔍 Source Code

**[🔗 Captcha Engine Source Code »](https://github.com/sominshah/Captcha-Engine/tree/master/Captcha-Engine/captcha/engine/version/one)**

> _No need to download the full source – follow the simple steps below to integrate it into your application._

---

## 📦 How to Use Captcha Engine in Your Java Web App

### ✅ Step 1: Download the JAR

📥 [Download JAR File](https://github.com/sominshah/Captcha-Engine/blob/master/Captcha-Engine/WEB-INF/lib/captcha_v.1.jar)

---

### ✅ Step 2: Add to Project

Place the downloaded `.jar` file in your project’s library folder:
```
WEB-INF/lib/
```

---

### ✅ Step 3: Configure `web.xml`

Add the following servlet and mapping in your `web.xml`:

```xml
<servlet> 
  <servlet-name>CaptchaEngine</servlet-name>
  <servlet-class>captcha.engine.version.one.web.CaptchaEngineWeb</servlet-class>

  <init-param>
    <param-name>CaptchaHeight</param-name>
    <param-value>50</param-value>
  </init-param>

  <init-param>
    <param-name>CaptchaWidth</param-name>
    <param-value>150</param-value>
  </init-param>

  <init-param>
    <param-name>NumberOfFonts</param-name>
    <param-value>6</param-value>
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
</servlet-mapping>
```

> All parameters are optional. If you skip them, default values will be used.

---

### ✅ Step 4: Display CAPTCHA on Your HTML Page

Use the following `<img>` tag in your form:

```html
<img src="/TestCase/captcha">
```

This loads a dynamically generated CAPTCHA image from your servlet.

---

### ✅ Step 5: Validate CAPTCHA in Your Servlet/Service

#### 📥 Import the necessary class
```java
import captcha.engine.version.one.pojo.*;
```

#### 🔍 Retrieve the Captcha object from session
```java
Captcha captcha = (Captcha) request.getSession().getAttribute("Captcha");
```

#### ✅ Validate user-entered value
```java
boolean isValid = captcha.isValid(captchaStr); // where captchaStr is the user input
```

> The method `isValid(...)` returns `true` if user input matches the actual CAPTCHA string.

---

## 🧾 Default Configuration Parameters

| Parameter         | Default     | Description                                |
|------------------|-------------|--------------------------------------------|
| CaptchaHeight     | `50`        | Height of the CAPTCHA image                |
| CaptchaWidth      | `150`       | Width of the CAPTCHA image                 |
| NumberOfFonts     | `5`         | Number of fonts randomly applied           |
| BackgroundColor   | `White`     | Image background (e.g., Green, Blue, Gray) |
| FontColor         | `Black`     | CAPTCHA text color                         |

---

## 🧪 Test Case

🧾 [View Full TestCase Example](https://github.com/sominshah/Captcha-Engine/tree/master/Captcha-Engine)

---

## ✅ Tips

> - The CAPTCHA object is stored in `HttpSession` to support multi-user environments.  
> - Always include the JAR file in both compile and runtime classpaths.  
> - Customize the servlet by modifying the `<init-param>` values in `web.xml`.

---

Feel free to fork or contribute to the repo!
