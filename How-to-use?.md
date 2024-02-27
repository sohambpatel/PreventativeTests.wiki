# Preventative Tests: Parallel Functional/Security/Performance Execution and Recommendation from AI
- When you run the preventativetestframework jar, you will see the following page
- For this kind of test, please select "Preventative Test, Parallel Execution : Start Testing" Option
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/83f5a4b6-2fef-4b07-b025-c9edc5cd6294)
- Once you select the option above, you will be navigated to another ui which looks like below, please fill the valid input and start working on the same
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/e054e45e-7103-4ebc-a535-fe1ce881ed8a)
Please enter the URL which you want to test and for config properties, we have uploaded the sample config.properties in the same repo at https://github.com/sohambpatel/PreventativeTests/blob/main/preventativetestframework/Inputs/config.properties
- Click on the Start button to start your test
- If you dont provide the config properties or you provide incorrect config properties, you will get following error which is expected
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/4830fd15-8aa0-4f62-b2a2-6a1afe3a0a88)
- If you dont provide the valid URL, you will again get another error which is also expected and as follows
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/6491f345-84e9-4893-a633-efd591806e56)
- Please make sure you run the ZAP before you start testing, otherwise you will get the proxy error which is also expected as you havent started ZAP and browser proxy is set to it as per config properties
- Upon entering both the inputs properly, browser instance will be opened and you can start testing on the same browser instance
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/76859e57-830f-4655-b102-03922b036fed)
- Once you are done executing the scenarios, click on stop button which will create 4 files in your downloads folder, JS/consolelogs/performancelogs and security_zap_report.html
- If you want also recommendations from LLM which we are using right now chatgpt 3.5, you can hit the Get Recommendation button and same recommendations files will be created

# Preventative Test, Finalizing Test Suite Based on Synthetic App Monitoring
- When you run the preventativetestframework jar, you will see the following page
- For this kind of test, please select "Preventative Test, Finalizing Test Suite Based on Synthetic App Monitoring" Option
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/aa5edf6c-f655-4097-80f7-3cb117a8d393)
- Upon selecting the above option you will get another screen as follows
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/54e3395b-216a-4754-96b4-8d47ad7016ec)
- Please provide 3 inputs, 1. Synthetic App monitoring Output file path, sample is provided [here](https://github.com/sohambpatel/PreventativeTests/blob/main/preventativetestframework/Inputs/input.json) 2. Enter the json path which will be till your exception hierarchy in the json like "$.exceptions[].exception", please notice that exception is an array and we have just given [] to it so that logic will pick parent and children separately, please use [Json path Evaluater](https://jsonpath.com/) if you have any doubt  and Test Repo Path for which the sample is given [Sample Test Repo](https://github.com/sohambpatel/PreventativeTests/tree/main/preventativetestframework/Inputs/TestRepo)
- if you dont enter "Synthetic App Monitoring Output File Path" or "Enter Json Path", you will get following error accordingly which is expected
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/9ba6b13a-b250-4ebc-b59e-f5fd6578ce87)
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/fb786314-5103-4cb5-857c-0fe195ca2e8a)
- Upon successful execution of above, 2 files will be saved in your downloads folder 1. classname.txt 2. methodname.txt, these files are generated after parsing the exceptions from the synthetic app monitoring output
- If you dont provide Test Repo Path and hit the Get Test Cases button, you will following error which is expected
![image](https://github.com/sohambpatel/PreventativeTests/assets/99457759/9e8ce626-c99d-46f1-8578-db5fdb2281cf)
- We have provided sample test repo [Sample test repo ](https://github.com/sohambpatel/PreventativeTests/tree/main/preventativetestframework/Inputs/TestRepo)
- If these files are empty or not present, we have triggered a console logs, please monitor the same
- After successful execution of above, you will get finalisedtestcases.txt file generated in your downloads folder which has test case paths
- This works based on the code coverage information added into tests so this is prerequisite, all the test cases should have code coverage information attached to them like class name and method name
 

