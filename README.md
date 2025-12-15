Login Interface: Simple, client-side authentication against hardcoded demo accounts (e.g., username: "user1", password: "pass123").

External Question Loading: Uses the fetch API to load quiz questions and details (like quizTitle and questions) from an external questions.json file asynchronously. A fallback is included if the JSON file fails to load.

Single-Page Flow: Transitions smoothly between the Login, Loading, Quiz, and Results containers using JavaScript.

Quiz Navigation: Supports moving to the next and previous questions (prev-btn, next-btn), plus direct navigation via numbered question buttons (questions-nav).

Progress Tracking: Displays the current question number, total questions, and a visual progress bar based on answered questions.

Timer: Includes a 5-minute (300 seconds) countdown timer that automatically submits the quiz when time runs out.

Instant Feedback: Provides visual and textual feedback (correct/incorrect and explanation) immediately after an option is selected.

Results & Review: Calculates the final percentage score and displays a detailed review of all questions, showing the user's answer, the correct answer, and the time taken.

Responsive Design: Styled using modern CSS for a clean look on various screen sizes (using media queries for responsiveness).

Toast Notifications: Provides non-intrusive feedback for login status, errors, and quiz completion.