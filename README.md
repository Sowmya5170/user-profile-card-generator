# User Profile Card Generator

A beginner-friendly Flask project. Users enter a name, bio, and HTTPS image URL. The browser sends the form data to a Flask backend using a JSON `POST` request. The backend validates the input and returns JSON. The page builds a profile card from that response.

## Features

- Name, bio, and image URL form
- JavaScript `fetch()` sends JSON to `POST /profile`
- Server-side validation with clear HTTP 400 errors
- Bio limited to 300 characters
- Image URL must be a valid HTTPS URL
- User text is displayed with `textContent`, not inserted as HTML
- Responsive profile card

## Project structure

```text
user-profile-card/
├── app.py
├── README.md
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    └── style.css
```

## Setup and run

1. Install Python 3.
2. Open this folder in VS Code.
3. Open **Terminal → New Terminal**.
4. (Recommended) Create a virtual environment:

   ```bash
   python -m venv venv
   ```

5. Activate it:

   Windows PowerShell:
   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   Windows Command Prompt:
   ```cmd
   venv\Scripts\activate
   ```

6. Install Flask:

   ```bash
   python -m pip install -r requirements.txt
   ```

7. Start the app:

   ```bash
   python app.py
   ```

8. Open this address in your browser:

   `http://127.0.0.1:5000`

Keep the terminal running while you use the app. Press `Ctrl + C` in the terminal to stop it.

## Test the application

### Valid submission
- Name: Sowmya
- Bio: I am learning Python and Flask.
- Image URL: use a publicly accessible image URL that starts with `https://`

Expected: a profile card appears.

### Invalid submission
- Leave one field empty, or enter an image URL beginning with `http://`.

Expected: the page displays an error. The backend responds with HTTP 400 for invalid input.

### Safe text test
Enter this as the bio:

`<b>hello</b>`

Expected: the page displays the characters `<b>hello</b>` as text, not as bold HTML.

## Upload to GitHub

1. Create a new **public** repository on GitHub named `user-profile-card-generator`.
2. Do not add a README on GitHub if you are uploading this existing project folder with its README.
3. In the VS Code terminal, make sure you are inside the `user-profile-card` folder.
4. Run these commands one by one:

   ```bash
   git init
   git add .
   git commit -m "Add user profile card generator"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/user-profile-card-generator.git
   git push -u origin main
   ```

5. Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to sign in, complete the sign-in in your browser.

## Screenshots for submission

Take screenshots of:
1. A successful profile card.
2. An invalid form submission showing an error.
3. The GitHub repository page showing the project files.

Add the screenshots to this README if required by your course.

## Notes

- Do not upload your virtual environment folder (`venv`) to GitHub.
- Do not upload passwords, access tokens, or other secrets.
- This is a local Flask development server, suitable for learning and demonstration.

##Project Screenshots

###1. Valid Submission

The application successfully generates a profile card with valid user details.
![Valid Submission](valid.png.jpeg)

###2. Invalid Submission

The application displays an error message when an invalid image URL is entered.
![Invalid Submission](invalid.png.jpeg)

###3. HTML Safety Test

HTML entered in the bio field is displayed as plain text.
![HTML Safety Test](safe-text.png.jpeg)

##Project Features

- Profile card generation
- User input validation
- Flask backend integration
- Error handling
- Safe text rendering

##Technologies Used

- Python
- Flask
- HTML
- CSS
- JavaScript
