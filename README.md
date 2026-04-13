#  POE PART 1
The main purpose of this project is to create an interactive chatbot that educates users about cybersecurity topics such as password safety, phishing, and safe browsing, while also demonstrating core programming concepts like classes, objects, methods, loops, and input validation.

When the program starts, the first component is the voice_logo class which enhances user experience. It plays voice greeting using the soundPlayer class and then displays an ASCII art logo created by converting an image into grayscale and mapping it to characters. This makes the application more engaging and professional.

Next the program moves to the prompt_user class where the user is welcomed with a formatted message using different console colours. The system then prompts the user to enter their name.

This input is validated using a do-while and a validation method, ensuring the user cannot continue until a valid name is entered. Once accepted, the name is stored and used to personalise all chatbot responses.

After that (the system), the system enters a chat class, which is the main logic of the chatbot. It uses Arraylists to store answers, keywords, and ignored words, allowing the chatbot to match user input with relevant cybersecurity responses.

The system processes user input by checking for keywords like password, phishing, and browsing. If a match is found, it returns the correct response. If the input is not understood, it provides a default response asking the user to rephrase.

The chatbot also includes an exit command, allowing the user to type "exit" to end the conversation, safely.

Overall, this project demonstrates strong use of object-oriented programming, input validation, file handling concepts, keyword matching logic and user interaction design all structured in a clean and modular system.

In conclusion, the chatbot successfully delivers cybersecurity awareness in an interactive and user friendly way while showcasing solid programming principles
