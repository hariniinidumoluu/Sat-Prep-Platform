# Sat-Prep-Platform

## Project Goal 
Many students struggle to prepare for the SAT because high-quality tutoring and practice resources can be expensive. I wanted to create a completely free SAT preparation website that helps students practice Math and Reading & Writing, identify their weak areas, and learn from their mistakes through explanations and targeted practice. My goal is to make SAT preparation more accessible and less stressful for students, with plans to eventually expand to ACT and AP exams.

## MVP Features:
- Take diagnostic quizzes for SAT Math and Reading & Writing.
- Practice specific topics using separate question banks.
- Receive targeted practice recommendations based on missed topics.
- View automatic grading, answer explanations, and performance by topic.
- Create a student profile using a username.
- Save quiz scores and view previous results.

## V2.0 - Full-Length Adaptive SAT Test
  For V2.0, I added a full-length adaptive SAT practice test with 98 questions across Math and Reading & Writing. I created six new question banks and pages for starting the test, completing modules, and viewing results. 
  Based on Module 1 scores, students receive an easier or harder Module 2. The full-length test also includes the same features as the regular practice quizzes, including grading, explanations, topic performance, and saved results. The full-length test is currently untimed. 

## Roadmap
- [x] Create and organize the GitHub repository.
- [x] Build a Java server to run the website.
- [x] Create the website using HTML and CSS.
- [x] Create a question bank for SAT Math and Reading & Writing.
- [x] Implement the quiz system and automatic grading.
- [x] Add explanations for incorrect answers.
- [x] Develop targeted practice based on students' weak areas.
- [x] Save student scores and progress using Java file I/O.
- [x] Add a full-length adaptive SAT test as the Schedule feature.
- [x] Develop V2.0 on a separate feature branch and merge it into main. 
- [x] Test the website, fix bugs, and finalize the README.
- [x] Update the system diagram to include V2.0.
- [x] Test the setup instructions from a fresh clone.
- [x] Record and link the final video walkthrough.

## Future Improvements
- [ ] Make the website look and feel more like the actual digital SAT.
- [ ] Add a timer to full-length SAT practice tests.
- [ ] Continue improving adaptive difficulty to better match the digital SAT.
- [ ] Use AI to generate a larger variety of realistic exam-style new SAT practice questions.
- [ ] Add answer verification for generated questions.
- [ ] Create personalized study plans based on student performance.
- [ ] Add interactive AI tutoring to help students understand difficult concepts.
- [ ] Expand the platform to support ACT and AP preparation.

## Tech Stack
- Java: Server, quiz management, adaptive testing, grading, and progress tracking.
- HTML and CSS: Website pages and styling.
- Bash: Script to compile and run the Java server.
- Arrays and ArrayLists: Store and manage questions and answers.
- Java file I/O: Read question banks and save student progress.
- Text files: Store questions and results locally without a database.
- Git and GitHub: Version control and feature development.
The project does not use JavaScript, external APIs, or frameworks.

## Setup and Usage:
- You need JDK 25 or newer, Git, Bash, and a web browser.
- Open a terminal and run:
  ```bash
    git clone https://github.com/hariniinidumoluu/Sat-Prep-Platform
    cd Sat-Prep-Platform
    bash run.sh
  ```
- The Bash script compiles the Java files and starts the server on port 8080.
- Open the following address in your browser: http://localhost:8080
- To stop the server, press Ctrl+C in the terminal.
-  The computer must remain running while using the website.

## How to Use
- Open the website and enter a username to select a student profile.
- Choose SAT Math, SAT Reading & Writing, or the full-length SAT practice test.
- For Math and Reading & Writing, take a diagnostic or select a topic to practice.
- Submit answers to receive a score, explanations, and performance by topic.
- Use targeted practice to work on topics you missed.
- For the full-length test, complete four modules. The difficulty of each subject's second module depends on the first module's score.
- Select View Progress to review saved results.

## Example Input & Output
# Example Input: 
A student completes the 16-question SAT Reading & Writing diagnostic and submits their answers.
# Example Output:
The student's score and performance by topic are saved and displayed under their profile.

<img src="docs/reading-writing-progress.png" alt="SAT Reading and Writing Progress" width="400">

## System Diagram

<img src="docs/System%20Diagram.png" alt="SAT Prep Platform System Diagram" width="400">


The website connects to SatServer, which handles browser requests and directs them to the appropriate Java classes. QuizHandler manages regular quizzes, while AdaptiveTestHandler and AdaptiveTest manage the full-length adaptive test. Questions are loaded from local text files, and student results are saved using Java file I/O.

## Testing & Project Status

The original MVP has been implemented and tested for diagnostic quizzes, topic practice, targeted practice, grading, and saved progress. V2.0 adds full-length adaptive SAT practice tests, which were developed on a separate feature branch and merged into main. The six question banks have been reviewed. Final testing of the merged version and setup instructions from a fresh clone is still pending.

## Video Demo

[Watch My CS 193 Final Project Walkthrough](https://youtu.be/TrySj5C9Sz8)
