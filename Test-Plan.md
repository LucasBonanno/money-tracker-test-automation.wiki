# Test Plan

## Introduction

Test plan can be defined as a document for a software project that defines the approach, scope, and intensity of the software testing effort. A test plan has the essential purpose of how to test, when to test and who will confirm it.


- ### [POC - Automation with the Playwright tool](###POC-Automation-with-Playwright-tool)

### POC Automation with Playwright tool

#### Overview
This Report will help to have a metric on how efficient the Playwright automation tool can be compared to Selenium for UI tests and REST-assured for API tests.

#### Goals
- Develop a POC using Playwright.
- Bring relevant and objective information regarding test results.
- Decide with the team which will be the best application automation tools to be use.

#### Test Strategy

Develop at least a simple front and back test using Playwright to allow to have an analysis.

**Maven Dependencies to use Playwright to automate UI and API:**

    <dependency> 
        <groupId>com.microsoft.playwright</groupId> 
        <artifactId>playwright</artifactId> 
        <version>1.33.0</version>
    </dependency> 
    <dependency>
        <groupId>org.junit.jupiter</groupId> 
        <artifactId>junit-jupiter-api</artifactId> 
        <version>5.9.3</version>
    </dependency>

##### COMMENTS:
- Playwright only needs one dependency to run in UI and API.

**Dependencies for using Selenium and REST-assured to automate UI and API:**

    <dependency> 
        <groupId>org.seleniumhq.selenium</groupId> 
        <artifactId>selenium-java</artifactId> 
        <version>4.6.0</version>
    </dependency> 
    <dependency>
        <groupId>junit</groupId> 
        <artifactId>junit-jupiter-api</artifactId> 
        <version>5.9.3</version>
    </dependency>
    <dependency>
        <groupId>io.github.bonigarcia</groupId> 
        <artifactId>webdrivermanager</artifactId> 
        <version>3.3.0</version>
    </dependency>
    <dependency>
		<groupId>io.rest-assured</groupId>
		<artifactId>rest-assured</artifactId>
		<version>${rest.assured.version}</version>
	</dependency>

##### COMMENTS:
- Selenium - For UI only, needs one or more dependents. The dependency io.github.bonigarcia (unofficial dependency) is necessary to easily manage the required driver, it is not exactly mandatory.
- REST-assured - For API only, needs one or more dependencies. Your Dependencies have some vulnerabilities, according to the maven repository.

**Code example from Playwright with Java to test UI:**

    // component
    public final String email = "//*[@data-testid='__Email__']";
    
    // behavior
    public void setEmail(String text){
        page.fill(email, text); 
    }
    
    -----------
    
    @Test
    public void loginTest() {
        loginPage.setEmail("lucas@parsly.com");
        loginPage.setPassword("Katipo@01");
        loginPage.clickLoginButton(); assertThat(page).hasURL(Pattern.compile(".*onboarding"));
        page.screenshot(new Page.ScreenshotOptions().setPath(Paths.get("example.png")));
    } 

##### COMMENTS:
- Playwright demonstrated high performance by not needing a driver to run. Writing code is the same as in Selenium.
- The playwright presented a performance of 3 - 5 in the total of the test, that's an average of about 2 min and half seconds in a pool of 500 tests.

**Code example of Selenium with Java to test UI:**

    // component
    public final By email = By.xpath( "//*[@data-testid='__Email__']" );

    // behavior
    public void setEmail( String text ) {
        getDriver().findElement( email ).clear();
        getDriver().findElement( email ).sendKeys( text ); 
        
    }
    
    —----

    @Test
    public void loginTest() {
        loginPage.setEmail("lucas@parsly.com"); 
        loginPage.setPassword("Katipo@01"); loginPage.clickLoginButton();
        String URL = loginPage.getCurrentUrl();
        assertThat(URL, "https://staging.parsly.net/login/onboarding" ); assertThat(page).hasURL(Pattern.compile(".*onboarding"));
    } 

#### COMMENTS:
- Selenium is less performance efficient because it needs a driver to run. This is necessary to configure manually.
- To upload a driver and start the selenium on average it takes about 3 - 5 seconds for each test and for a simple login test itself something like 3 - 5 to run. This would average about 4 min in a pool of 500 tests.

**Code example of Playwright with Java to test API:**

    @Test
    public void postUsersLogin() throws ParseException {
        JSONParser parser = new JSONParser();
        JSONObject json = (JSONObject) parser.parse("{\"email\":\"user@parsly.com\",\"password\":\"somePass\"}");
        playwright = Playwright.create();
        Map<String, String> header = new HashMap<>(); header.put("Accept", "*/*"); header.put("Content-Type", "application/json");
        
        // call in api
        APIResponse response = playwright.request().newContext(new APIRequest.NewContextOptions().setExtraHTTPHeaders(header)).post("https://staging.parsly.net/api/hospitad/auth/users/login", RequestOptions.create().setData(json));
        
        System.out.println("AUTOMATION LOG json response.body().toString(): " + response.headers()); 
        System.out.println("AUTOMATION LOG json response.text(): " + response.text());
        
        assertTrue(response.ok());
        
        // close request 
        response.dispose(); 
        playwright.close();
    } 

##### COMMENTS:
- Playwright needs to close the request layer explicitly.
- Log not very readable, needs direct handling in the code.
- Performance is the same as REST-assured.

**Example of REST-assured code with Java for API:**

    @Test
    public void postUsersLogin() throws ParseException {
        RequestSpecBuilder request = new RequestSpecBuilder(); request.setAccept("*/*"); request.setContentType("application/json");
        JSONParser parser = new JSONParser();
        JSONObject json = (JSONObject) parser.parse("{\"email\":\"lucas@parsly.com\",\"password\":\"Katipo@01\"}");
        RequestSpecification requestSpec = request.build();
        Response response = given().log().all().spec(requestSpec).body(json).post("https://staging.parsly.net/api/hospitad/auth/users/login");

        response
            .then()
            .statusCode(200)
            .log()
            .all();
    }

##### COMMENTS:
- REST-assured does not need direct handling in the code to have a clear and readable log.
- Performance equal to Playwright.

##### Notes and Considerations:

Both tools cover the needs required by the project. And there is some smooth difference between them.
**Playwright:**
- It presented a performance advantage because it does not need driver settings to run tests in the UI, as it does not use it.
- Also an advantage with dependency run UI and API tests.
  **Selenium and REST-assured:**
- Selenium is UI-only and required on a driver to run tests. Less performative compared to Playwright.
- Selenium is a tool already used and maintained for a long time and by most automation projects.
- REST-assured para APIs, It is a tool already used and maintained for a long time and by most automation projects.

### Links:
- #### [POC - Repository](https://github.com/parslylabs/parsly-qa/tree/poc)
- #### [Playwright](https://playwright.dev/java/)
- #### [Selenium](https://www.selenium.dev/)
- #### [REST-assured](https://rest-assured.io/)

