# ST10519673A.GwentshuProg5121My_ChatApp
First, I created a Java class called MyChatApp and declared three variables to store the user’s username, password, and phone number.

Next, I wrote a method called checkUserName to make sure the username is valid. In this method, I checked that the username contains an underscore and is no longer than five characters.

After that, I created another method called checkPasswordComplexity. In this method, I looped through each character of the password to check if it contains at least one capital letter, one number, and one special character. I also made sure the password is at least eight characters long.

Then, I added a method called checkCellPhoneNumber to validate the phone number. I made sure the number starts with “+27” and does not exceed 12 characters.

Once the validation methods were done, I created a registerUser method. In this method, I called all the validation methods. If any of the inputs were incorrect, I returned an error message. If everything was correct, I stored the user’s details and returned a success message.

Next, I wrote a loginUser method to check if the entered username and password match the stored values.

After that, I added a method called returnLoginStatus to display a message depending on whether the login was successful or not.

Finally, I wrote the main method. In this part, I used JOptionPane to ask the user to input their username, password, and phone number. I then called the registerUser method and displayed the result. If registration was successful, I asked the user to log in and displayed the appropriate success or error message based on their input.
