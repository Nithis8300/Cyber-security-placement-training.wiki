Today we learned about how to do xss cross site scripting(in testfire website) attack using "Burpsuite" tool.

Step 1: copied the payload code from github.
Step 2: clone the copied payload in terminal and install it.
step 3: open burpsuite. 
step 4: In burpsuite select proxy option and open the browser named chromium in the burpsuite.
step 5: search testfire website in the browser.
step 6: Go to the sign in page and fill the username and password in the field.
step 7: Start the intercept on and after give login.
step 8: Now you can see the intercept capture the login request, in the login request you can able to see the username and password in plain text.
step 9: Select them all and send to intruder and after sending to intruder add dollar($) symbol to the username and password.
Step 10: And then load payload that you have cloned from the github.
Step 11: Start Attack.
step 12: You can get the result.

![Screenshot_2024-07-15_01_52_38](https://github.com/user-attachments/assets/6c72af41-f832-4466-a089-9a3004bfdc46)
![Screenshot_2024-07-15_01_57_07](https://github.com/user-attachments/assets/e898fac2-851a-48a8-bb44-e01110f278e5)
![Screenshot_2024-07-15_02_18_35](https://github.com/user-attachments/assets/a69f4804-b99b-4c7e-86bd-821ebbd5d9f6)
