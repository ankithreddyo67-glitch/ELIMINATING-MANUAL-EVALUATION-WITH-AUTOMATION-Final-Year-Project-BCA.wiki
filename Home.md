<html>
<body>
<!--StartFragment--><h1>Welcome to the AutoExam AI Wiki</h1><p><strong>Eliminating Manual Evaluation with Automation</strong> is a BCA final-year project that brings exam creation, submission, grading, and results into one web application. AutoExam scores objective answers against an answer key and suggests marks for written answers using reference answers and rubric keywords. Faculty can review those suggestions, adjust marks, and publish results.</p><h2>Run the project locally</h2><ol start="1"><li>Extract <code dir="ltr">AutoExam-All-Folders.zip</code> and open a terminal in <code dir="ltr">AutoExam-Website-Server-40</code>.</li><li>With Python 3.10 or newer, run <code dir="ltr">python app.py</code>.</li><li>Open <a href="http://127.0.0.1:8000"><span><span>http://127.0.0.1:8000</span></span></a> and use the demo credentials printed in the terminal.</li></ol><p>The first launch creates a local SQLite demo database. To run with Flask, install the dependencies with <code dir="ltr">python -m pip install -r requirements.txt</code> before starting the server.</p><h2>Try the exam workflow</h2><div><div><div>
Role | What to try
-- | --
Faculty | Open Exams & Question Bank, add questions, preview a draft, and publish the exam. After submission, use Submissions & AI Review to review answers and publish the result.
Student | Open Available Exams, complete and submit an exam, then check My Results & AI Feedback after faculty publish the grade.
Admin | Manage demo accounts and subjects, assign restricted exams, and review recorded activity in Audit Trail.

</div></div></div><p>The standalone ML package demonstrates descriptive-answer scoring with synthetic examples. The website has its own built-in evaluator and uses SQLite by default.</p><h2>Read the guides</h2><ul><li><a href="https://github.com/ankithreddyo67-glitch/ELIMINATING-MANUAL-EVALUATION-WITH-AUTOMATION-Final-Year-Project-BCA"><span><span>Project repository</span></span></a></li><li>For detailed instructions, see the README included with each project package.</li></ul><!--EndFragment-->
</body>
</html>Welcome to the AutoExam AI Wiki
Eliminating Manual Evaluation with Automation is a BCA final-year project that brings exam creation, submission, grading, and results into one web application. AutoExam scores objective answers against an answer key and suggests marks for written answers using reference answers and rubric keywords. Faculty can review those suggestions, adjust marks, and publish results.
Run the project locally
1. Extract AutoExam-All-Folders.zip and open a terminal in AutoExam-Website-Server-40.
2. With Python 3.10 or newer, run python app.py.
3. Open http://127.0.0.1:8000/ and use the demo credentials printed in the terminal.
The first launch creates a local SQLite demo database. To run with Flask, install the dependencies with python -m pip install -r requirements.txt before starting the server.
Try the exam workflow
Role	What to try
Faculty	Open Exams & Question Bank, add questions, preview a draft, and publish the exam. After submission, use Submissions & AI Review to review answers and publish the result.
Student	Open Available Exams, complete and submit an exam, then check My Results & AI Feedback after faculty publish the grade.
Admin	Manage demo accounts and subjects, assign restricted exams, and review recorded activity in Audit Trail.


For a proctored demo, enable proctoring when creating the exam. The browser can record events such as tab changes. Faculty can inspect those events alongside the submission.
Find the code
Folder	What it contains
AutoExam-Website-Server-40	Runnable website, Python backend, local SQLite setup, and tests
AutoExam-JavaScript-34	Browser modules for navigation, exams, grading screens, and proctoring
AutoExam-HTML-CSS-34	HTML entry page and stylesheets for the portal, exam room, and reports
AutoExam-Python-34	Training, scoring, batch review, and evaluation tools
AutoExam-ML-34	Standalone grading demo with synthetic datasets and a trained model
AutoExam-MySQL-34	Separate MySQL setup with tables, views, reports, and integrity checks


The standalone ML package demonstrates descriptive-answer scoring with synthetic examples. The website has its own built-in evaluator and uses SQLite by default.
Read the guides
- [Project repository](https://github.com/ankithreddyo67-glitch/ELIMINATING-MANUAL-EVALUATION-WITH-AUTOMATION-Final-Year-Project-BCA)
- For detailed instructions, see the README included with each project package.