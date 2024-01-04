Welcome to the nodeBOT wiki!

# Chatbot Program

This program is a chatbot application written in JavaScript. It uses the Google Generative AI module to generate responses to user input. The chatbot is capable of having a conversation with the user, and it stores the conversation history for future reference.

## Features

1. **Environment Variables**: The program uses the dotenv module to load environment variables from a .env file. This is where the API key for the Google Generative AI module is stored.

2. **Google Generative AI**: The Google Generative AI module is used to generate responses to user input. The program creates an instance of GoogleGenerativeAI with the API key.

3. **Readline Interface**: The readline module is used to create an interface for input and output in the console.

4. **Conversation History**: The program stores the conversation history in an array. Each conversation consists of a question from the user and an answer from the chatbot.

5. **Menu Options**: The program provides a menu with several options, including reading the README.md file, displaying information about the author, chatting with the bot, displaying prior conversations, and exiting the program.

6. **Error Handling**: The program includes error handling for invalid user input and issues with reading the README.md file.

7. **Graceful Shutdown**: The program listens for a command event (Ctrl+C) and shuts down gracefully when this event is detected.

This program is a great example of a simple but effective chatbot application using Google's Generative AI. It demonstrates good practices in terms of security (with the use of environment variables), user interaction (with the readline interface and menu options), and error handling.

## Installation and Setup

1. **Prerequisites**: Ensure you have Node.js installed on your machine. You will also need an API key from Google Generative AI.

2. **Installation**: Clone the repository to your local machine and run `npm install` to install all necessary dependencies.

3. **Setup**: Create a `.env` file in the root directory and add your Google Generative AI API key as `API_KEY`.

4. **Running the Program**: Use the command `node chatbot.js` to start the program.

## Usage

To interact with the chatbot, follow the prompts in the console. You can ask the bot questions, view prior conversations, read the README.md file, view information about the author, or exit the program.

## Contributing

Contributions are welcome! Please fork this repository and open a pull request to add enhancements, fix bugs, or make other improvements.

## License

This project is licensed under the MIT License.
