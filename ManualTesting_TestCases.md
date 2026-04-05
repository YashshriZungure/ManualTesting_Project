# Manual Testing Test Cases

| Test Case ID | Module | Test Case Description | Steps | Expected Result | Actual Result | Status | Bug ID | Severity | Priority | Notes |
|--------------|--------|---------------------|-------|----------------|---------------|--------|--------|---------|---------|-------|
| TC001 | Login | Valid login | 1. Open website URL 2. Enter valid username/password 3. Click Login | Dashboard opens | Dashboard opened successfully | Pass | - | - | - | - |
| TC002 | Login | Invalid password | 1. Enter username 2. Enter wrong password 3. Click Login | Error message displayed “Invalid credentials” | Error message displayed | Pass | - | - | - | - |
| TC003 | Login | Empty username | 1. Leave username blank 2. Enter password 3. Click Login | Error message “Username required” displayed | Error message displayed | Pass | - | - | - | - |
| TC004 | Login | Empty password | 1. Enter username 2. Leave password blank 3. Click Login | Error message “Password required” displayed | Error message displayed | Pass | - | - | - | - |
| TC005 | Registration | Valid registration | 1. Open Registration page 2. Fill all mandatory fields correctly 3. Click Register | Registration successful | Registration confirmation displayed | Pass | - | - | - | - |
| TC006 | Registration | Invalid email | 1. Enter invalid email format 2. Fill other fields 3. Click Register | Validation error “Invalid email format” | Validation error displayed | Pass | - | - | - | - |
| TC007 | Registration | Password mismatch | 1. Enter password 2. Enter different confirm password 3. Click Register | Error message “Password mismatch” | Error message displayed | Pass | - | - | - | - |
| TC008 | Registration | Empty mandatory fields | 1. Leave required fields blank 2. Click Register | Validation error displayed | Validation error displayed | Pass | - | - | - | - |
| TC009 | Forgot Password | Valid email | 1. Open Forgot Password page 2. Enter registered email 3. Click Reset | Password reset email sent | Email received successfully | Pass | - | - | - | - |
| TC010 | Forgot Password | Invalid email | 1. Enter unregistered email 2. Click Reset | Error message “Email not registered” displayed | Error message displayed | Pass | - | - | - | - |
