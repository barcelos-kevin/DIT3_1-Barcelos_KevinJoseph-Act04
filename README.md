# How did you implement event handling for user actions?

I learned how to handle events by attaching a listener to my "Submit" button. I used the setOnClickListener method on the button in my MainActivity.kt file. This tells the app to "listen" for clicks on that specific button. When a click happens, the code inside the listener runs, which for me was grabbing the text from the input fields.

# What techniques ensured a smooth and stable interaction?

To make it stable, I made sure the app wouldn't crash if the user entered something that wasn't a number in the "Age" field. I used a try-catch block to handle this. If the text can't be turned into a number, the catch block prevents a crash. I also used trim() to clean up any extra spaces the user might type, which makes the input cleaner.

# What improvements would you add in future versions?

In the future, I would like to improve the user feedback. Right now, I'm using a simple Toast message, which is good, but I think I can make it better. Instead of just a plain text pop-up, I would like to design a custom notification or dialog that includes icons—like a green checkmark for success or a red warning sign for errors. This would make the feedback more visual and easier for users to understand at a glance. I could also explore using a Snackbar to show the message, as it's more integrated into the UI and can include actions.






