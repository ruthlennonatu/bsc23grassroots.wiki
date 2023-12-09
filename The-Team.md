### Cross Browser Compatibility Tester - Michael 

The main purpose of this is to ensure working features across all browsers. The browsers that we are testing are:
- Firefox
- Chrome
- Edge

These tests are resource heavy, **SO WE ONLY RUN THESE ON MAIN PULL REQUESTS**

Jobs involved:
- Created tests with **Selenium** to ensure working features across multiple browsers. 
- Created GitHub action to ensure *only ran on main* 

--- 
### Unit Testing - Matthew

The main purpose of this is to ensure methods we have written work as intended. Unit testing insures the minimum coverage for edge cases where things can go wrong with our code, and they will. 

Unit Tests are the least resource intensive, so these *can be run all the time.* 

Jobs involved: 
- Creating Unit tests with **PyTest** 
- Creating a GitHub action to run the unit tests

---
### Automatic Documentation - Mahjabin 

The main purpose of this is to automatically create API documentation HTML that we can just host on our GitHub repo or website if we have one. 

We as a team need to follow the standard comment practices for this to work. 

Jobs involved:
- Creating an action that will produce HTML code (This assumes code is commented with [PEP8](https://peps.python.org/pep-0257/) standard)
- Host that HTML code somewhere (GitHub Pages or custom URL)
- We will be using MKDoc for this

---
### Security and Linting - Pratik and Faran

The main purpose of this is to ensure we don't have any code that is know to be insecure. Either how connections are made or we have **secret tokens** publicly available. **It is important not have secrets seen publicly, because it's like storing your email and password publicly**

Tools we are using are:
**Synk** -  A **SAST** (Static application security testing) Tool. This will scan our code without running it, to see if there are any securities issues with the code before it is ran

**OWASP ZAP** - A **DAST** (Dynamic application security testing) Tool. This does black box testing of the website, tests vulnerabilities known relating to it. 


Synk jobs involved: 
- Creating a GitHub action file to give access to read the repo code for **Synk**
- Using that access will perform the scan 
- Should produce a report

OWASP ZAP jobs involved: 
- Creating a GitHub action that will build a docker container
- Then Running the docker container
- Using OWASP ZAP, will run tests to check for vulnerabilities while it's running 

**Linting** our files isn't as important as security, but it helps the team stay consistent with styling. It will highlight syntax errors and conventions if we aren't following them. Example:

```python
# This is wrong
function aTestFunction() 

# This is right
function a_test_function()
``` 

Tools we are using:
- Flake8

Jobs involved:
- Creating a GitHub action
- Getting a report

---

### Performance Testing - Mark and Jing Ming
The main purpose of performance testing is to ensure our pipeline can perform as best as possible with no issues. Locust is the performance tool we will be using. Locust is an open-source load testing tool that gauges the number of concurrent users a system can handle.

Jobs involved:
-Creating a GitHub action
-creating a locust file
-getting a report

### Cloud Technologies - Pratik and Juliane 

