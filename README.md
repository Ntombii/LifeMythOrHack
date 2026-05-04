# LifeMythOrHack
Introduction
 This is a flashcard game that consist of Myth and Hacks. Players get to test their common sense and learn useful and safe real-world shortcuts. The pp consists of statements that loops through set of questions. The scree should display set of questions and answer options with feedback whether the answer is correct or not. An update on the core counter for correct answers. The score can only be seen once all questions are answered. 
After the final question the players total score is calculated and the player is able to navigate to the score screen where the feedback is given based on the total score. The player is able to go back to the main screen to play again or exit.



Design Consideration

To run the development environment, the following hardware is required: OS: Windows (10/11), macOS (12+), or modern 64-bit Linux.
RAM: 8GB minimum; 16GB+ is recommended for emulator usage.
Storage: 8GB minimum, with higher capacity recommended for better performance.
CPU: Processor supporting virtualization (Intel 8th Gen+ or AMD Ryzen). Display: 1280x800 minimum, with 1920x1080 recommended.
Internet: Required for libraries and updates.
Software Requirements JDK: A Java Development Kit must be installed.
IDE: Android Studio, featuring first-class Kotlin support. Version Control and Hosting. 
The project is hosted on GitHub, providing a reliable remote repository to ensure code security and ease of deployment. Using Git-based version control, every modification is tracked, allowing developers to experiment without risk to the main project codebase

Main Activity
Activity that has a description of the game and how to play the game.  Tap “Hack” if you think the statement is true,"Myth” if statement is false.
<img width="271" height="580" alt="image" src="https://github.com/user-attachments/assets/80b67e50-3a1a-4ecd-b225-11329ac39ab2" /> 

QuizActivity
Activity has two answer option that the player has 
 <img width="286" height="585" alt="image" src="https://github.com/user-attachments/assets/fa49ee0d-2b73-425e-9926-9ea46b1244ed" />

Button Next is visible once player select an answer. A feedback is given “Correct” if player answered correct option
 <img width="262" height="560" alt="image" src="https://github.com/user-attachments/assets/bc8f2fe0-b2f9-4de6-b6df-f71718934662" />

Feedback “Wrong” once player has answered wrong option. Next button goes to the next statement
<img width="276" height="601" alt="image" src="https://github.com/user-attachments/assets/1c4dfe02-9bf8-4ccb-a515-df5e6c6b1a6e" />

Last statement has “See Results” option that intents to the Score Activity
<img width="283" height="587" alt="image" src="https://github.com/user-attachments/assets/78c9b7d2-f9c8-47c9-90d6-23367d618596" />

Score activity has calculated the score of a player based on the players answered options and a feedback is given. Two button options to either “Review Answers “ or “Go To Main
<img width="285" height="596" alt="image" src="https://github.com/user-attachments/assets/18525d4b-b020-46e4-a2f8-dc60873e6311" />

“Review Answers” button reviews all statements and players results and correct answers
<img width="279" height="594" alt="image" src="https://github.com/user-attachments/assets/91010881-8ebc-4bf4-84a1-ea3c9e4ec501" />

Player clicks back and tap “Go To Main” button
<img width="285" height="596" alt="image" src="https://github.com/user-attachments/assets/9f0ad108-9abd-459f-9d74-bf8425abee81" />

Player can either start the game or exit.
<img width="271" height="580" alt="image" src="https://github.com/user-attachments/assets/dcb31c94-e957-4527-a50a-6ceed68870b8" />








 
   
 


 
 

 
 









