# SpoilerAlert API Testing 📋

API testing documentation for the SpoilerAlert application tested using Hoppscotch.

## 👩‍💻 Author
Rena Saheel — QA Engineer  
📧 renasaheel@gmail.com  
🔗 github.com/Rena-Saheel

## 🛠️ Tools Used
- Hoppscotch (API testing tool)
- Google Sheets (test documentation)

## 📋 Test Coverage

| Module | Total Tests | Pass | Fail |
|--------|------------|------|------|
| SignUp | 13 | 2 | 11 |
| Login | 9 | 5 | 4 |
| Email Verification | 4 | 3 | 1 |
| Incident Reports | 10 | 7 | 3 |
| **Total** | **36** | **17** | **19** |

## 📌 What is Tested
- User SignUp with valid and invalid data
- Login with valid, invalid, and blank credentials
- Email verification flow
- Incident report creation and retrieval
- Required field validations
- Error message verification

## 🐛 Key Bugs Found
- Signup accepts blank required fields (fullname, username, email, password)
- Invalid email format accepted during signup
- Login returns "Invalid credentials" instead of specific error for blank fields
- Incident report created successfully with blank location and title

## 📁 File
