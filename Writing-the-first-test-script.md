Now that you have installed all the basics stuff to start automating, let's write a simple program to launch a browser and open a website.
# Opening Google 
Here's the sample code for opening the Google page. Follow these instructions if you don't have any idea on Eclipse or Java. If you have experience in using Eclipse, go ahead with the code.

Steps (Please follow these if you are completely new to programming and Eclipse):
1. Open the installed Eclipse and click on File->New->Java Project
2. Give a suitable project name. (seleniumLearning) and click on Finish.
3. There will be an src folder. Right-click on that -> New -> Package ->Give a suitable package name (com.selenium.learning)
4. Right click on that package -> new Class -> Give a name to the class (LaunchGoogle)
5. Copy the below code in the main method of your LaunchGoogle class.

`package seleniumLearning;`
`import org.openqa.selenium.By;`
`import org.openqa.selenium.WebDriver;`
`import org.openqa.selenium.firefox.FirefoxDriver;`
`public class LaunchGoogle{`

`public static void main(String[] args) throws InterruptedException {`
		`// TODO Auto-generated method stub`
		`System.setProperty("webdriver.gecko.driver", "D:\\gecko\\geckodriver.exe");  `
		`WebDriver driver = new FirefoxDriver();`
		`driver.navigate().to("http://www.google.com");`
		`driver.findElement(By.name("q")).sendKeys("Bishop heber trichy");`
		`driver.navigate().back();`
		`driver.navigate().refresh();`
		`Thread.sleep(3000);`
		`driver.close();`
		`driver.quit();`
`}`