To run the playwright tests, you cannot use the hosted version of the app. Instead, you must run the app locally.
<br>
The main reason for this is that the hosted version of the app uses Google OAuth for authentication. Google OAuth cannot be used inside any automated browser like Playwright.
<br>
Follow these steps to run the app locally:

1. Clone the `oauth-workaround` branch of the project with the following line:
```bash
git clone -b oauth-workaround git@github.com:LJulien27/StudyInterrupt.git
```

2. Start local mongodb database with docker
```bash
docker run -d -p 27017:27017 --name mongodb -d mongo
```

3. Open `Backend` directory in Pycharm and create a run configuration similar to the one below
<img width="868" height="701" alt="pycharm-run-configuration" src="https://github.com/user-attachments/assets/2bb46a48-8e4e-4879-a48b-a1a97e5d4438" />

4. Install dependencies
```bash
cd frontend
npm install
```

5. Install playwright
```bash
npm install --save-dev @playwright/test
npx playwright install chromium firefox
```

6. Create a user
```bash
cd frontend
npm start
```
Run backend (see step 3)
<br>
Go to: [link text](http://localhost:8000/docs)
<br>
Scroll down to "POST /users Add User".
<br>
Click on "Try  it out!" button in top right.
<br>
Replace `username`, `email`, `password` and `google_id` fields with the values from the screenshot below for example.
<img width="1437" height="643" alt="create-user-1" src="https://github.com/user-attachments/assets/348bcaec-0648-4ce1-b596-79ffd53b0f66" />
<br>
Copy the `_id` string from the response body (see screenshot).
<img width="1434" height="480" alt="create-user-2" src="https://github.com/user-attachments/assets/69ffa73e-5b59-4e4a-8889-aadb1c647569" />

7. Hardcode the `_id` you copied at step 6 in the following locations:
- the value of `DEV_USER_ID` on line 21 in file `frontend/src/components/Quiz.tsx`
- the value of `DEV_USER_ID` on line 22 in file `frontend/src/components/QuizCreate.tsx`
- the value of `creator_id` on line 13 in file `frontend/tests/takeQuizAssociation.spec.ts`
- the value of `creator_id` on line 13 in file `frontend/tests/takeQuizFillBlank.spec.ts`
- the value of `creator_id` on line 13 in file `frontend/tests/takeQuizMultiSelect.spec.ts`
- the value of `creator_id` on line 13 in file `frontend/tests/takeQuizSingleSelect.spec.ts`

8. Run the playwright tests
To run all the tests:
```bash
npx playwright test
```
To run a specific test in debug mode:
```bash
npx playwright test tests/takeQuizSingleSelect.spec.ts --headed --project=chromium --debug
```

> 📌 **Important:**
> The frontend and backend must be running in the background for the playwright tests to run.
> Run frontend: `cd frontend && npm start`
> Run backend: see step 3



