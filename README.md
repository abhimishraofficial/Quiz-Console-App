# Quiz Application

A simple Java-based quiz application using a `Question` class to represent multiple-choice questions. This project demonstrates object-oriented programming concepts such as encapsulation and class design.

## Features

- Create and manage multiple-choice questions.
- Store question text, options, and the correct answer.
- Encapsulation using private fields and public getters/setters.
- Easy extension for full quiz logic.

## Project Structure

QuizApplication/
│
├── src/
│ └── Question.java # POJO class for questions
├── Main.java # (Optional) Main class to run quiz
└── README.md

bash
Copy code

## Usage

1. Clone the repository:

```bash
git clone https://github.com/your-username/quiz-application.git
Compile the Java files:

bash
Copy code
cd quiz-application/src
javac *.java
Run the program:

bash
Copy code
java Main
Example
java
Copy code
Question q = new Question();
q.setId(1);
q.setQuestion("What is the capital of France?");
q.setOpt1("Berlin");
q.setOpt2("Paris");
q.setOpt3("Madrid");
q.setOpt4("Rome");
q.setAnswer("Paris");

System.out.println(q.getQuestion());
System.out.println("Options: " + q.getOpt1() + ", " + q.getOpt2() + ", " + q.getOpt3() + ", " + q.getOpt4());
System.out.println("Correct Answer: " + q.getAnswer());
Contributing
Feel free to submit pull requests to improve the quiz application, add features, or fix bugs.

License
This project is licensed under the MIT License.

yaml
Copy code
