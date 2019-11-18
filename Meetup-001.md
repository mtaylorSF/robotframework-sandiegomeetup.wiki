## 11-19-2019
## Getting started with Robot Framework

#### Prerequisites
1. [Python Installed](https://github.com/robotframework/robotframework/blob/master/INSTALL.rst)-_(virtualenv works too!!!)_
2. [PIP Installed](https://ahmadawais.com/install-pip-macos-os-x-python/)
3. Browser Drivers - chromedriver & geckodriver - download and mv to `/usr/local/bin`
4. Robot Framework Installed `pip install robotframework` or `pip install -r requirements.txt`

PC Setup - https://www.swtestacademy.com/getting-started-robotframework/

## Test Cases Structures
[Source found here](https://github.com/mtaylorSF/robotframework-sandiegomeetup/tags)
### 01_launchBrowser.robot
* **[Basic]** Use the SeleniumLibrary to run a single Test Cases
### 02_launchBrowser.robot
* **[Basic]** Convert the single test case to a Keyword and reuse it to drive additional test cases
### 03_launchBrowser.robot
* **[Intermediate]** Convert Keyword to Suite Setup and reduce the test cases down to there core assertions
### 04_launchBrowser.robot
* **[Intermediate]** Move Keyword to a resource file and convert xpath elements to variables  

## Different Browser / Same Tests
### Command line Argument Change 
`robot -v BROWSER:FIREFOX -d test_output tests/04_launchBrowser.robot`